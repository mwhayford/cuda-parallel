---
name: cuda-profiling
description: Profiles CUDA workloads with Nsight Systems and Nsight Compute, interprets timelines and kernel metrics, and suggests concrete optimizations. Use when the user mentions profiling, Nsight, GPU utilization, occupancy, memory throughput, kernel hotspots, or performance regression investigation.
---

# CUDA Profiling

## Choose the tool

| Tool | Use when |
|------|----------|
| **Nsight Systems** (`nsys`) | End-to-end timeline: CPU threads, CUDA API, kernels, copies, syncs, multi-GPU. Start here for "why is it slow?" |
| **Nsight Compute** (`ncu`) | Single-kernel deep dive: occupancy, memory hierarchy, instruction mix, source correlation. Use after identifying hot kernels in Systems. |

## Nsight Systems (CLI, Windows-friendly)

Capture a session (adjust app and args):

```bash
nsys profile -o report --trace=cuda,nvtx,osrt --stats=true your_app.exe [args]
```

Open `report.nsys-rep` in the Nsight Systems GUI for timeline analysis.

**Read the timeline for:**

- Large gaps: CPU not submitting work, serial syncs (`cudaDeviceSynchronize`), or idle GPU between kernels.
- Copy/compute overlap: H2D/D2H should overlap with compute when using streams; otherwise copies may serialize the pipeline.
- Many small kernels: launch overhead dominates; consider fusion or fewer launches.
- NVTX ranges: if the app marks phases with NVTX, align stalls with labeled regions.

## Nsight Compute (CLI)

Profile specific kernels (by name regex or launch index):

```bash
ncu --set full -k regex:YourKernel -o ncu_report your_app.exe [args]
```

Or launch the GUI and attach to a process for interactive section selection.

**Prioritize metrics when tuning:**

- **Occupancy**: not always the limiter; low occupancy with memory-bound kernels can still be fine. Combine with memory throughput.
- **Memory throughput**: achieved vs theoretical DRAM bandwidth; watch L2/TEX hit rates if provided by section.
- **Warp stall reasons**: often "Memory Throttle", "Not Selected", or "Barrier" — stalls guide whether to fix memory access, divergence, or synchronization.

## Workflow

1. **Systems first**: confirm GPU busy vs idle, find the top time consumers (kernels + copies + sync).
2. **Compute second**: drill into 1–3 hot kernels; export or screenshot key sections when reporting back.
3. **Change one variable**: e.g. block size, shared memory, fusion, streams — re-profile the same capture settings for comparison.

## Reporting back to the user

- State **bottleneck class**: CPU bound, PCIe/copy bound, kernel memory bound, kernel compute bound, or sync/launch overhead.
- Tie recommendations to **evidence** (timeline range, section name, or metric).
- Avoid generic advice if metrics contradict it (e.g. "raise occupancy" when the kernel is DRAM-latency bound).

## Pitfalls

- **Debug builds** distort timing; profile **Release** with optimizations on unless debugging a correctness interaction.
- **First-run** GPU warmup: discard first iteration or use a warm-up loop before capture.
- **Synchronization**: extra syncs added for profiling can hide async overlap; compare with and without when investigating overlap.
