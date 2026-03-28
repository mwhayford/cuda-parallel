---
name: cuda-cpp-review
description: Reviews CUDA C++ changes for correctness, safety, and performance pitfalls using a focused checklist. Use when reviewing diffs, pull requests, kernel changes, memory management in .cu/.cuh files, or when the user asks for a CUDA code review.
---

# CUDA C++ Code Review

## Correctness and safety

- [ ] **Return codes**: every `cuda*` API call checked or wrapped; kernel launches followed by `cudaGetLastError()` (and sync when required for ordered errors).
- [ ] **Sizes**: allocation, `memcpy`, and kernel grid cover the full problem size; no off-by-one or mixed byte vs element counts.
- [ ] **Out-of-bounds**: global indices derived from `blockIdx`, `threadIdx`, and strides are in range; shared memory indices respect declared bounds.
- [ ] **Uninitialized memory**: outputs fully written before read on device or host; no reliance on undefined shared/global state across launches without documentation.
- [ ] **Race conditions**: atomics or barriers used when multiple threads touch the same location without a proven independent mapping.
- [ ] **Double free / use-after-free**: host pointers not used after `cudaFree`; device pointers not aliased incorrectly across lifetimes.

## Host/device boundaries

- [ ] **Invalid device code**: host-only APIs not called from `__device__` code; file split sensible (`.cu` vs `.cpp`) for compilation units.
- [ ] **POD / layout**: structs passed to kernels are trivially copyable with stable layout; no pointers that only make sense on host unless explicitly managed (e.g. unified memory) and documented.
- [ ] **const correctness**: `__restrict__` or const pointers where aliasing should be forbidden for clarity and optimization.

## Synchronization and streams

- [ ] **Default stream**: implicit sync behavior understood; no accidental serialization of independent work.
- [ ] **Async copies**: matching stream on memcpy and kernel when overlap is intended; events used where ordering is required.
- [ ] **Synchronize calls**: `cudaDeviceSynchronize()` justified (correctness, timing, debugging) — not scattered as a substitute for proper stream ordering.

## Performance (flag only when relevant to the change)

- [ ] **Launch config**: block size and grid documented or conventional; shared memory/static limits not exceeded.
- [ ] **Memory coalescing**: global access patterns likely coalesced or justified (e.g. reduction patterns).
- [ ] **Divergence**: warps avoid unnecessary branch imbalance in hot paths.
- [ ] **Occupancy vs registers**: very high `__launch_bounds__` or register pressure noted if occupancy could collapse.

## CMake / build (if diff touches build)

- [ ] **Arch**: `CMAKE_CUDA_ARCHITECTURES` appropriate; PTX included if forward-compat needed.
- [ ] **Separable compilation / device link**: multi-TU device code linked correctly.

## Feedback format

Use severity labels:

- **Blocker**: undefined behavior, unchecked errors that hide failures, clear OOB or race.
- **Should fix**: likely bug under edge cases, fragile API usage, sync misuse that kills performance goals stated in the task.
- **Suggestion**: clarity, maintainability, or incremental performance.

End with a **one-line summary** of overall risk (low / medium / high) for the changed CUDA surface area.
