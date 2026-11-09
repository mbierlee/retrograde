# WASM memory allocator review

Commit `ef59638e` (branch `raw`), 2026-11-09. Toolchain: LDC 1.43.0 (LLVM 22.1.8), dub 1.42.0, Node 22.

Reviewed for correctness only. No engine code was changed; all experiments ran on throwaway copies.

Scope: `source/retrograde/wasm/memory.d`, plus what its guarantees depend on: the JS runtime, the engine's allocation call sites and the WASM build configuration.

## Summary

**The allocator's core logic is sound.** Close reading plus 1.5 million randomized operations found no corruption in any configuration, including about 27,600 real out-of-memory failures. The problems are around that core:

- **The compiler assumed things about `malloc` that are false for this allocator.** I demonstrated wrong code from this in a small test. The shipping build didn't contain the pattern, but only because of how inlining happened to fall. Both WASM builds now compile with `--fno-builtin`, which fixes it.
- **Running out of memory silently corrupts memory.** Null writes don't trap on WASM, and several paths write through an unchecked allocation. Demonstrated on the JS asset path.
- **The tests never run the allocator the way it ships.** The suite runs unoptimized with `MemoryDebug`, while the sandbox ships at `-O3` without it, which is why the first problem stayed hidden.

Finding 1 is fixed by the `--fno-builtin` configuration change. The other findings need code changes.

| # | Finding | Severity | Evidence |
|---|---------|----------|----------|
| 1 | LLVM assumes `malloc` touches no visible memory | High (latent) | Wrong code demonstrated; fixed by `--fno-builtin`, now applied |
| 2 | Out of memory leads to writes through null | High | Corruption demonstrated on the asset path |
| 3 | `memmove` bounds checks vanish when optimized | Medium | Tests fail at `-O3`; shipping IR has no calls to it |
| 4 | Pointers into a page's unused tail trap instead of being rejected | Low | Reproduced |
| 5 | `memmove` bounds check can overflow | Low | Reproduced |
| 6 | Allocator is unguarded before init, and failed init is ignored | Low | Before-init reproduced; failed init by reading only |
| 7 | `free_sized` missing from the WASM facade | Low | By reading |
| 8 | The allocator is never tested in its shipping configuration | Medium | Ran it: 9 tests fail |

## Findings: allocator and callers

### 1. LLVM assumes `malloc` touches no visible memory

LLVM recognizes `malloc`, `calloc`, `free`, `realloc`, `memmove` and others by name and applies C library assumptions, even though these are our own definitions in the same compilation unit.

Worse, when it rewrites `realloc(null, n)` into `malloc(n)`, it writes library attributes onto the *definition* of `malloc`. From the IR of the sandbox `--build=release` build:

```llvm
define noalias noundef ptr @malloc(i32 noundef) ...
attributes = { nofree nounwind willreturn allockind("alloc,uninitialized") allocsize(0)
               memory(inaccessiblemem: readwrite) "alloc-family"="malloc" }
```

`memory(inaccessiblemem: readwrite)` says `malloc` reads and writes nothing the caller can see. That's false here: its state lives in module globals (`firstFreeRun`, `partialPages`, `mapStartPage` and so on). A two-file compile confirmed the trigger: the attributes appear with a literal `realloc(null, n)` and disappear without it. The engine source has no such literal call, so in the shipping build the null most likely becomes visible after inlining.

**Demonstration.** A function reads `mapStartPage` on both sides of an allocation that relocates the page map:

| Build | Compiled `movedAcross` | Reported move / actual move |
|-------|------------------------|-----------------------------|
| `-O3` | `malloc` call, then `ret i32 0` | **0 / 1 (wrong)** |
| `-O3 --fno-builtin` | Reloads the global after the call | 1 / 1 |

This test pinned `malloc` as non-inlined with a pragma, to match how those calls appear in the shipping build.

**Impact today.** In the shipping IR, 16 functions keep a direct `malloc` call and 57 engine functions have allocator internals inlined (`HashMap` and `Array` code, `processInput`, and others). **No function is in both groups**, so I found no miscompile in today's binary. Nothing enforces that, and any code change can alter inlining. If the groups overlap, a function could keep using the old page-map address after `malloc` relocates the map and write allocator state into released memory.

A separate attempt with `free` also forced inline did *not* miscompile: the globals were reloaded after the call, probably because the branches in `free` clobber memory first. So the hazard depends on the shape of the code.

**Fix.** Compile all WASM builds with `--fno-builtin`. Verified: the attributes are gone, the demonstration is correct, `memcpy`/`memmove`/`memset`/`memcmp` contain no calls to themselves, and tests and stress pass. It makes the sandbox release binary about 9% larger (261,390 to 285,919 bytes); runtime cost wasn't measured. It may also make the `@optStrategy("none")` workarounds on `memset` and `calloc` unnecessary, but I didn't test removing them.

**Applied** after the review: `wasmtest/dub.json` and the sandbox's `wasm` configuration now compile with `--fno-builtin`. Native builds don't get it; there `malloc` and the others are the C library's, so LLVM's assumptions hold.

### 2. Out of memory leads to writes through null

Address 0 is valid memory on WASM, so a null write doesn't trap. With `--stack-first`, the low 1 MiB is the stack, with static data directly above it and the heap above that. A large enough write through null therefore runs over the stack, then static data, then the allocator's own state.

**JS asset path.** `webruntime/retrograde-runtime.js:695-702` uses the result of `malloc` unchecked; the error path at `:714` does the same.

**Demonstration:** with linear memory capped at 16 MiB and the heap exhausted, a 1.3 MiB asset was written to address 0. It overwrote static data, and the allocator's next trap printed its message as garbage because the string itself had been replaced with asset bytes:

```text
Assertion error: ������������������������
RuntimeError: unreachable
    at mallocSmall ... at malloc ... at retrograde-runtime.js:714
```

That trace also shows a second problem: the `.catch` at `:711` catches failures from the D callbacks in `.then`, then calls back into the instance. In that case it also skips the `free` at `:709`.

**Engine call sites with no null check:**

| Location | Code |
|----------|------|
| `std/assets.d:276`, `:341` | `malloc` then `memcpy` |
| `std/string.d:96`, `:107`, `:114`, `:125` | `realloc`, mostly followed by `memcpy` |
| `std/string.d:279`, `:287`, `:690` | `calloc`/`malloc` then write |
| `std/collections.d:2129`, `:2476`, `:2498`, `:2547`, `:2552` | `HashMap` nodes and buckets |
| `std/memory.d:95` | `makeRawArray` |

**Checked only by `assert`,** which `-release` removes: for example `std/collections.d:72`, `:671`, `:721`, `:1380`, `:1811`, `:2985`, and `makeRaw` in `std/memory.d`. The shipping build uses `-release`, so these are unchecked too.

`if (p is null) { assert(0, "..."); }`, as at `std/collections.d:298-301`, is the right form: `assert(0)` survives `-release` as a trap.

**Fix.**

1. Pick one policy: out of memory is fatal unless the caller explicitly handles it. Add small trapping helpers to `retrograde.std.memory` and use them at these sites.
2. In JS, check for `wasmPtr === 0` when `data.length > 0` and report failure without allocating. `assetFetchError` builds a `String`, which allocates, so that path needs a form that doesn't.
3. Move the `free` to a `finally`, and don't treat a `WebAssembly.RuntimeError` as a fetch error.

### 3. `memmove` bounds checks vanish when optimized

The documentation at `wasm/memory.d:1651-1673` promises `memmove` returns null on a bounds violation. LLVM treats `memmove` as the C function, which always returns its destination, so the call is replaced and the checks don't run.

- **At `-O3`,** the tests at `wasm/memory.d:2838`, `:2851`, `:2863`, `:2873` and `:2903` fail, including the one that rejects writes into allocator metadata.
- **In the shipping IR,** there are no direct calls to `memmove`. All 13 uses are `llvm.memmove`, and since the module has `+bulk-memory` these should lower to `memory.copy`.
- **The one caller that relies on the check,** `_d_array_slice_copy` at `compiler/ldc.d:24-25`, works today only because debug builds aren't optimized (finding 8).

**Fix.** Keep `memmove` plain C semantics and move the checks to a differently named function such as `checkedMemmove`, called from `_d_array_slice_copy`. `--fno-builtin` keeps explicit `memmove` calls honest (those tests pass with it), but copies the compiler generates itself still bypass the checks, so it doesn't make the contract true everywhere.

### 4. Pointers into a page's unused tail trap instead of being rejected

17 of the 26 size classes don't divide 4096 evenly, leaving unused bytes at the end of the page. A pointer there gets a slot index past the end, and the allocator treats that as a broken internal invariant:

| Call (class 48, first slot) | Result |
|-----------------------------|--------|
| `free(p + 4080)` | `free: slot out of range`, then trap |
| `memmove(p + 4080, src, 4)` | `heapAllocationInfo: slot out of range`, then trap |

The documentation at `wasm/memory.d:1219-1221` says invalid frees are "reported and rejected in all builds", and `memmove` documents a null return. This is a caller error, and an off-by-one in a caller could plausibly land here. `realloc` already handles it correctly.

**Fix.** At `wasm/memory.d:1281-1283`, call `reportInvalid` and return. At `:1087-1089`, return `HeapPointerKind.freed`.

### 5. `memmove` bounds check can overflow

`offset + count > capacity` at `wasm/memory.d:1686` and `:1698` can wrap. `memmove(a + 16, b + 16, size_t.max - 7)` wraps to 8, passes both checks, and copies until `memory access out of bounds`, overwriting everything from `dest` to the end of memory. A negative size computed by a caller is exactly the bug this check should catch.

**Fix.** Test `offset > capacity || count > capacity - offset`. The first half is needed because under `MemoryDebug` an interior pointer can sit past the requested size.

### 6. Allocator is unguarded before init, and failed init is ignored

`partialPages` (`wasm/memory.d:230`) is zero before init, and 0 is a valid page index, not `NoPage`. `malloc` (`:1154`) has no guard, although `free` and `realloc` do. Reproduced without calling init:

- `malloc(16)` returns null, having written to low memory.
- `malloc(8192)` never returns: `findRun` (`:788`) loops because a zeroed entry's `next` is 0.

Nothing reaches this today: `_start` only sets hooks, and `initEngine` initializes first.

Separately, `initEngine` logs a failed `initializeHeapMemory` and still calls `initFunction()` (`engine/runtime.d:150-156`), on a heap with no valid map. From reading the code, the next allocation writes through that state before trapping; I didn't run this.

**Fix.** Make init failure fatal. Statically initializing `partialPages` and `firstFreeRun` to `NoPage` would send a too-early `malloc` to the slow path, where a `pagesBase is null` trap costs the fast path nothing (not tested).

### 7. `free_sized` is missing from the WASM facade

`std/memory.d:17` doesn't re-export it on WASM, while `:33` defines it on native, so importing it from the facade only compiles on native. There are no callers yet. **Fix:** add it to the import list.

### Minor notes (by reading)

- Init's size check at `wasm/memory.d:1819` ignores `heapOffset`, so a nonzero offset can leave less than `initialHeapSize`. Only tests use an offset.
- `llvm_wasm_memory_size(0) * _64KiB` is `int * int`. The results that get converted to `size_t` come out right below 4 GiB, but `printDebugInfo` (`:1900`) would print a negative size from 2 GiB.

## Findings: testing

### 8. The allocator is never tested in its shipping configuration

The sandbox's `--build=release` uses `-release -enable-inlining -O3`, with no `MemoryDebug`. At the time of the review the suite only ran unoptimized, with `MemoryDebug`.

Running the suite at plain `-O3` without `MemoryDebug` (with asserts kept on) gave these failures, and everything else passed:

| Test line (`wasm/memory.d`) | Test | Cause | With `--fno-builtin` |
|-----------------------------|------|-------|----------------------|
| `:2410` | `calloc` refuses overflow | LLVM deleted the unused `calloc`; the test compiled to an unconditional assert failure | Passes |
| `:2517` | `calloc` bump zero-skip (`b is a`) | Probably LLVM assuming two allocations are distinct (inferred, IR not read) | Passes |
| `:2727` | `memset` sets memory | Writes to a string literal, which is undefined behaviour **in the test** | Still failed; the test now uses a writable buffer and passes |
| `:2838`, `:2851`, `:2863`, `:2873`, `:2903` | `memmove` bounds and rejection | Finding 3 | Passes |
| `:2984` | `calloc` zeroes after relocation | **Hangs forever.** `calloc` carries the library attributes in this build, so deleting the call or caching `firstFreeRun` would each explain it; I didn't confirm which | Passes |

**Fix.** Change `:2727` to use a writable buffer. Run the suite in all four combinations of `-O0`/`-O3` and with/without `MemoryDebug`.

**Partly applied** after the review: the test at `:2727` now uses a writable buffer, and `make run-tests-headless-optimized` (from `wasmtest/`) runs the suite at `-O3` with `--fno-builtin` and `MemoryDebug`. All 954 tests pass there and in the default run. The combinations without `MemoryDebug` aren't covered yet.

The suite also has no randomized test, and `checkHeapInvariants` doesn't walk partial lists, slot free lists or cell ownership. The harness used for this review does, but it isn't in the repo; it could be added under `version (WasmMemTest)`.

## Suggested fix order

1. Out-of-memory policy and the JS asset path (finding 2).
2. `memmove`: separate the checked version and fix the overflow (findings 3, 5).
3. Tail-pointer rejection (finding 4).
4. Init handling and the `free_sized` export (findings 6, 7).
5. Test matrix and randomized harness (finding 8).

## Checked and found sound

No need to re-review these without a reason:

- **Size classes:** the lookup table is proven at compile time, and every class is a multiple of 8, which backs the alignment promise.
- **Free runs:** tiling, boundary mirrors, front-carving, and coalescing with both neighbours.
- **Page-map growth:** the capacity formula checks out by hand for both relocation branches, and a failed grow leaves the old map in charge.
- **Stale `PageEntry*` after relocation:** I traced every path into `growHeap`, and each one re-indexes or stops using its entry.
- **`calloc` zero-skip:** nothing writes above the watermark. The skip path ran 120 times in the two runs that counted it (88 and 32), and every `calloc` result was byte-checked.
- **Small slots:** free lists, bitmaps and bump accounting, plus cell-pool lifecycle and rollback on failure in `newSmallPage`.
- **`realloc`:** in-place and moving paths, with the prefix preserved. A failed `realloc` leaves the original intact.
- **Pointer rejection:** double frees and interior frees (existing tests).
- **JS memory views:** created fresh on each use and after `malloc`, so growth can't leave a detached view (by reading).
- **Asset data lifetime:** D copies the data before JS frees it (by reading).
- **Stack layout:** `--stack-first` should make a stack overflow trap instead of running into static data (from the configuration; overflow itself not tested).

## How this was tested

Randomized stress: mixed `malloc`/`calloc`/`realloc`/`free` from 1 byte to 24 MiB, in phases that grow, churn and drain. It checked:

- A byte pattern on every block, which catches overlap and lost data.
- Zeroed `calloc` memory, preserved `realloc` prefixes, and originals left intact by a failed `realloc`.
- A full invariant walk every 500 operations.
- A full drain at the end of each seed, requiring every page back in a free run.

| Build | Operations | Out-of-memory returns | Result |
|-------|-----------|-----------------------|--------|
| `-O0`, `MemoryDebug`, fresh heap | 30,000 | 0 | Clean |
| `-O3`, `MemoryDebug` | 144,000 | 0 | Clean |
| `-O3` | 144,000 | 0 | Clean |
| `-O3`, 64 MiB cap | 144,000 | 2,159 | Clean |
| `-O3`, `MemoryDebug`, 64 MiB cap | 144,000 | 2,156 | Clean |
| `-O3`, 6.25 MiB cap | 144,000 | 11,842 | Clean |
| `-O3`, `MemoryDebug`, fresh heap, 32 MiB cap | 30,000 | 794 | Clean |
| Exact `--build=release` flags, attributes forced on | 144,000 | 0 | Clean |
| Same, 32 MiB cap | 144,000 | 3,491 | Clean |
| `--build=release` flags + `--fno-builtin` | 144,000 | 0 | Clean |
| Same, 32 MiB cap | 144,000 | 3,491 | Clean |
| Same, with `MemoryDebug` | 144,000 | 3,671 | Clean |

In the uncapped runs the heap reached about 1.3 GiB, and each run relocated the page map between 22 and 168 times. Only the "attributes forced on" runs are confirmed to match the shipping build's false `malloc` attributes.

**Limits:**

- Everything ran under Node (V8). Nothing ran in a browser, and the sandbox app itself was never started.
- Out-of-memory conditions were forced with the linker's `--max-memory`, not a browser's real limits.
- The `-O3` failure list in finding 8 was fully enumerated only without `MemoryDebug`. With `MemoryDebug`, the first failure was the same, and with `--fno-builtin` only `:2727` failed.
- Map relocation branches weren't counted separately in stress; the existing tests target each one.

## Not reviewed: performance

Out of scope for this pass. Noticed in passing, by reading:

- `memcpy` and `memmove` copy one byte at a time.
- Assets are buffered twice during loading: once by JS, once by `assetFetchComplete`.
- `growHeap` ignores a free run at the end of the heap, so it can grow more than needed, and can fail near the limit when a smaller grow would have fit.
- A huge `malloc` that's going to fail can still relocate the map into a free run and permanently keep the larger map: about 15 MiB for a 3 GiB request.
