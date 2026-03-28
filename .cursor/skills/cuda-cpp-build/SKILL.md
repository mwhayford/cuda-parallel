---
name: cuda-cpp-build
description: Builds, runs, and debugs CUDA C++ projects with CMake and NVIDIA tools on Windows. Use when compiling .cu files, fixing CUDA link or arch errors, setting CMAKE_CUDA_ARCHITECTURES, or when the user mentions nvcc, nsight, cuda-memcheck, or nvidia-smi.
---

# CUDA C++ Build (Windows)

## Verify GPU and toolkit

- `nvidia-smi` — driver and GPU visibility.
- `nvcc --version` — CUDA compiler on PATH (matches installed Toolkit).

## Configure and build (CMake)

From the repo root, out-of-source build:

```bash
cmake -S . -B build -G "Ninja" -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
```

If Ninja is unavailable, use `"Visual Studio 17 2022"` (or your installed VS generator) and `-A x64`.

## CUDA architecture

- Set once in CMake: `-DCMAKE_CUDA_ARCHITECTURES=native` for local GPU, or e.g. `75;86` for known targets.
- Mismatch symptoms: "no kernel image is available" → wrong arch or PTX not embedded for forward compatibility.

## Debug and correctness

- `cuda-gdb` / **Nsight** for device debugging (Linux more common; on Windows use Visual Studio + Nsight VSE or Nsight Systems/Compute for profiling).
- `compute-sanitizer` (replaces `cuda-memcheck` in newer toolkits) for memory and race checks.

## Common failures

- **Link errors** with multiple `.cu` objects: enable separable compilation and device symbol resolution on the consuming target.
- **Host compiler mismatch**: use a CUDA-supported MSVC version; check NVIDIA release notes for the toolkit version.

After changing rules or toolchain, reconfigure CMake (`cmake -S . -B build`).
