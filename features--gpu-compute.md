# GPU compute

The GPU backend lowers AdeshLang programs to MLIR and drives an external LLVM/MLIR toolchain (`mlir-opt`, `mlir-translate`, `llc`, `clang`) toward NVIDIA CUDA, AMD ROCm, Vulkan, and Apple Metal targets. The compiler emits MLIR text, shells out to those tools, and runs the resulting host binary. The backend exists only in debug builds (`cargo build`), and every failing pipeline step falls back to the interpreter so a program always produces output.

Code lives in `src/backends/mlir/`. The user-facing guide is `docs/gpu/gpu-guide.md`, with implementation notes in `docs/gpu/gpu-implementation.md`.

## Targets and auto-selection

`GpuTarget` in `src/toolchain/config/mod.rs` selects the GPU backend:

| Target | Vendor | Target IR / dialects | Accepted spellings |
| ------ | ------ | -------------------- | ------------------ |
| `Auto` (default) | resolved at runtime | depends on detection | `auto` |
| `Cuda` | NVIDIA | PTX via NVVM | `cuda`, `nvidia`, `nvptx` |
| `Rocm` | AMD | ROCDL | `rocm`, `amd`, `rocdl` |
| `Vulkan` | multi-vendor | SPIR-V | `vulkan`, `spirv`, `spir-v` |
| `Metal` | Apple | Metal | `metal`, `apple` |

With `Auto`, `resolve_target` in `src/backends/mlir/gpu.rs` picks a target from environment hints: `CUDA_VISIBLE_DEVICES` selects Cuda, `ROCR_VISIBLE_DEVICES` or `HIP_VISIBLE_DEVICES` select Rocm, `VK_ICD_FILENAMES` selects Vulkan, `METAL_DEVICE_WRAPPER_TYPE` selects Metal. If none is set the target stays `Auto` and the generic pipeline runs. Users choose explicitly with `--gpu-target=<target>`.

## The compile pipeline

`run --gpu` is orchestrated by `run_with_mlir_gpu` in `src/cli/backends.rs`, which is compiled only under `#[cfg(debug_assertions)]`. The stages:

1. **Frontend.** Source passes the normal path: `check_ownership_and_parse` (HIR plus ownership and borrow checking), then `MirModule::from_hir`, then `VirModule::from_mir`. GPU work therefore inherits the same compile-time memory safety as every other backend (see [Memory safety](systems--memory-safety)).
2. **VIR to MLIR.** `MlirBackend::compile_module` calls `lowering::lower_module` (`src/backends/mlir/lowering.rs`), producing MLIR text: a module with the `gpu.container_module` attribute, string constants as `llvm.mlir.global`, runtime declarations from `src/backends/mlir/arc_runtime.rs` (ARC plus libc `malloc`/`free`/`memcpy`/`memmove`/`memset`), one `func.func` per host function with `memref.alloca` locals, plus two GPU pieces per function: a `gpu.module @<fn>_gpu { gpu.func @<fn>_kernel(...) kernel { ... } }` from `generate_gpu_kernel`, and a host wrapper `func.func @<fn>_gpu_launch` from `generate_gpu_launch_wrapper` that calls `gpu.launch_func`. The kernel body opens with `gpu.thread_id` and `gpu.block_id` lookups and then lowers the VIR blocks through `lower_block_gpu`. The text is written to `<program>.mlir`.
3. **GPU kernel outlining.** `mlir-opt --gpu-kernel-outlining --canonicalize` produces `<program>.lowered.mlir`. The helper `gpu_pass_pipeline` in `src/cli/backends.rs` documents the intended per-target pass sets (CUDA and ROCm add `cse`); the live code path always uses the two flags above.
4. **LLVM dialect lowering.** `mlir-opt --convert-func-to-llvm --reconcile-unrealized-casts` produces `<program>.llvm_ready.mlir`.
5. **Translation.** `mlir-translate --mlir-to-llvmir` produces `<program>.ll`. This is the step that needs NVVM (CUDA) or ROCDL (ROCm) dialects registered inside `mlir-translate`; prebuilt LLVM binaries usually do not include them, and the failure message points at `adesh gpu-check`.
6. **Assembly and link.** `llc -filetype=asm` produces `<program>.s`, then `clang` links `<program>.exe` (Windows) or `<program>.out`. The compiled host binary is then executed and its output becomes the program output.

Every step is a subprocess call wired in `src/backends/mlir/pipeline.rs` (`MlirPipeline`, `MlirToolchain`). If any step fails or the toolchain is missing, `run_interpreter_fallback` runs the program through the interpreter while keeping the `.mlir` artifacts on disk for inspection. Because of that fallback, GPU runs always produce output; they just may not have executed on the GPU.

```mermaid
flowchart TD
    src["AdeshLang source"] --> hir["HIR (ownership + borrow check)"]
    hir --> mir["MIR"]
    mir --> vir["VIR"]
    vir --> mlir["MLIR text<br/>gpu.container_module + gpu.module kernels<br/>+ gpu.launch_func wrapper -> program.mlir"]
    mlir --> opt1["mlir-opt --gpu-kernel-outlining<br/>--canonicalize -> program.lowered.mlir"]
    opt1 --> opt2["mlir-opt --convert-func-to-llvm<br/>--reconcile-unrealized-casts -> program.llvm_ready.mlir"]
    opt2 --> tr["mlir-translate --mlir-to-llvmir<br/>-> program.ll (needs NVVM/ROCDL dialects)"]
    tr --> llc["llc -filetype=asm -> program.s"]
    llc --> clang["clang link -> host binary"]
    clang --> run["Execute host binary"]
    opt1 -. "any step fails or tools missing" .-> fb["Interpreter fallback<br/>(MLIR artifacts kept on disk)"]
    opt2 -.-> fb
    tr -.-> fb
    llc -.-> fb
```

`MlirBackend` itself only compiles: `execute_function` returns `NotImplemented` and points at this external pipeline, so there is no in-process MLIR execution path.

## Where the MLIR tools come from

The backend does not link against MLIR. It generates MLIR text and invokes external binaries, resolved in two places:

- `gpu::detect_toolchain` in `src/backends/mlir/gpu.rs` checks each tool by environment variable first (`ADESH_MLIR_OPT`, `ADESH_MLIR_TRANSLATE`, `ADESH_LLC`, `ADESH_CLANG`), then by scanning `PATH` (including `.exe` suffixes on Windows).
- `MlirToolchain::default` in `src/backends/mlir/pipeline.rs` uses the same variables, falling back to bare command names. For `clang` it also checks the bundled toolchain at `<ADESH_HOME>/toolchain/llvm/bin` via `bundled_root()` in `src/toolchain/resolver.rs`. That root is where `adesh toolchain install` puts the pinned LLVM/Clang/LLD plus MLIR tools, and `ADESH_TOOLCHAIN` points at it (see [Toolchain and self-update](systems--toolchain-and-update)).

There is no official prebuilt MLIR binary for Windows, and prebuilt LLVM packages generally lack the GPU translation dialects. `adesh toolchain install --system --build-mlir-source` builds `mlir-opt`, `mlir-translate`, `llc`, and `clang` from the pinned upstream source (`llvm-project-23.1.1.src.tar.xz`) with `-DMLIR_ENABLE_CUDA=ON -DMLIR_ENABLE_ROCM=ON`, so the translated `mlir-translate` can lower `gpu.module` content. The build takes roughly 30 to 90 minutes and needs CMake, Ninja or Make, a C++ compiler, and Python 3 (`src/toolchain/source_build.rs`). `mlir_gpu_dialects_available` in that file probes an installed `mlir-translate` with a minimal `gpu.module` to test whether the NVVM/ROCDL dialects are actually registered. MSYS2's `mingw-w64-x86_64-mlir` package works for the CPU-side passes but typically fails at the translation step for GPU targets.

## Kernel launch model

Launch configuration comes from `RuntimeConfig` in `src/toolchain/config/mod.rs` (`gpu_target`, `gpu_grid`, `gpu_block`, `gpu_shared_mem`) and the matching CLI flags in `src/toolchain/cli/args.rs`:

| Flag | Default | Meaning |
| ---- | ------- | ------- |
| `--gpu-target` | `auto` | Which backend to emit for |
| `--gpu-grid` | `1,1,1` | Thread blocks in the 3D grid |
| `--gpu-block` | `256,1,1` | Threads per block |
| `--gpu-shared-mem` | `0` | Shared memory per block, in bytes |

`GpuKernelConfig` in `src/backends/mlir/gpu.rs` carries the same triple. `generate_gpu_launch_wrapper` emits the grid and block dimensions as `arith.constant : index` values and one `gpu.launch_func @<fn>_gpu::@<fn>_kernel blocks in (%gx, %gy, %gz) threads in (%bx, %by, %bz) args(...)`, so the launch shape is fixed at compile time from the config rather than runtime values.

Data marshalling leans on unified memory instead of explicit transfers. `MemorySpace` distinguishes Global (0), Unified (1), Local/shared (3), and Private/registers (5), annotated onto `!llvm.ptr<N>` in the emitted loads and stores. `map_memory_space` maps heap values to Global and stack values to Local. For Cuda and Metal the launch wrapper notes that zero-copy unified memory is active (CUDA managed memory, Metal unified memory), which is how kernel arguments stay reachable from both host and device; inside a kernel, `Free` becomes a comment (`managed by host`) rather than a device allocation call. Explicit host-to-device `memcpy` plumbing does not exist yet; that is tracked as GPU memory management work in the roadmap of `docs/gpu/gpu-guide.md`.

Before the kernel body is emitted, `GpuOptimizationContext` runs three analyses (`analyze_divergence`, `analyze_memory_patterns`, `insert_barriers` in `src/backends/mlir/gpu.rs`): it records which values live in which memory space, marks branches whose condition may differ across threads in a warp, and inserts barrier points where a block writes shared memory before a later block reads it. The results are written into the MLIR as an optimization report comment block.

## The GPU-safe subset

`is_gpu_safe_instruction` in `src/backends/mlir/gpu.rs` classifies which VIR instructions may appear inside a kernel:

- **Safe:** constants (including strings, whose addresses are passed as data), integer and float arithmetic and comparisons, `Load`/`Store`/`Alloc`, local loads and stores, `Cast`/`Bitcast`, `Copy`/`Move`, array build and index, tuple, struct, object, and enum construction and access, ARC operations, and `Drop`.
- **Conditionally safe:** intrinsics, filtered by `is_intrinsic_gpu_safe`: math (`Sin`, `Cos`, `Tan`, `Log`, `Exp`, `Pow`), `MemCopy`/`MemMove`/`MemSet`, atomics (`AtomicLoad`, `AtomicStore`, `AtomicCAS`, `AtomicAdd`), bit counting (`CountOnes`, `CountZeros`, `LeadingZeros`, `TrailingZeros`), and `SizeOf`/`AlignOf`.
- **Rejected:** `Free` (kernels do not manage the host heap), `Call` (indirect calls are not supported on GPU), and any I/O, which is host-only.

On the standard library side, `adesh_core` (`src/stdlib/adesh_core/`) is the layer kernels can rely on: no allocator, no OS, no heap, just primitives, traits, `Option`, `Result`, and iterators, documented in `src/stdlib/mod.rs` as usable on GPU and in `no_std` environments. Heap-dependent `adesh_alloc` and OS-dependent `adesh_std` stay on the host side (see [Standard library](features--standard-library)).

## Checking your setup

`adesh gpu-check` (implemented by `run_gpu_check` in `src/main.rs`, calling `check_device_compatibility` in `src/backends/mlir/gpu.rs`) prints a per-line compatibility report with Ok/Missing/Error/Unknown statuses:

- `adesh gpu-check` - human-readable report; Missing entries hidden
- `adesh gpu-check -v` - includes optional and missing checks
- `adesh gpu-check --json` - machine-readable output for CI and scripts

It probes eight categories: environment overrides and vendor roots (Env), required tools `mlir-opt`/`mlir-translate`/`llc`/`clang` plus optional `nvidia-smi`, `rocm-smi`, `vulkaninfo`, `clinfo`, and the Metal compiler (Toolchain), then CUDA/NVIDIA, ROCm/HIP, Vulkan, OpenCL, Metal, and driver permissions. The same command backs the `adesh_gpu_check` MCP tool in `mcp/adesh_mcp/tools.py`, so an AI assistant can probe the GPU setup directly (see [MCP integration](features--mcp-integration)).

When a step fails mid-pipeline, the runner prints which stage broke, the tool's first error line, and where the partial artifact lives; the translation step also points at `adesh gpu-check` for details.

## The debug-only gate

The backend is gated behind `#[cfg(debug_assertions)]` in four places:

- the `ExecutionBackend::Gpu` variant (and its `"gpu"`/`"mlir-gpu"` parsing arm) in `src/toolchain/config/mod.rs`
- the `--gpu` flag handling in `src/toolchain/cli/args.rs`
- the dispatch arm in `src/main.rs`
- `run_with_mlir_gpu` in `src/cli/backends.rs`

The reason is stated in the guide's limitations section: the pipeline is not yet stable end to end. Kernel outlining works and valid `gpu.module`/`gpu.launch_func` MLIR is produced, but full on-device execution depends on NVVM/ROCDL translation support that prebuilt toolchains lack, and full kernel body lowering is still in progress, so generated kernels can be stubs ending in `gpu.return`. Until those land, the backend is treated as experimental and kept out of release builds.

What users see in a release build: the `Gpu` variant does not exist, and `--gpu` falls through to the generic unknown-option handling in the argument parser, which treats it as a positional argument. The flag does nothing; the program runs on whatever backend it otherwise would. The `--gpu-target`, `--gpu-grid`, `--gpu-block`, and `--gpu-shared-mem` flags still parse in release builds (they only fill config fields), and `adesh gpu-check` remains available in all builds.

## Examples and tests

`examples/gpu/` holds `README.md`, `device_info.adesh`, `matmul_gpu.adesh`, `reduction.adesh`, and a generated `matmul_gpu.mlir`. The `.adesh` examples demonstrate the planned GPU API; `matmul_gpu.adesh` prints that GPU support is in development and shows the intended `Tensor.randn(..., device='cuda')` shape rather than running kernels today.

Two test suites cover the internals without needing hardware: `tests/gpu_validation.rs` exercises the instruction safety classification and `GpuOptimizationContext`, and `tests/gpu_integration_e2e.rs` walks the optimization context workflow, memory space transitions, access pattern tracking, and kernel config variations. These run in normal `cargo test` and are described further in [Testing infrastructure](systems--testing-infrastructure).

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/backends/mlir/mod.rs` | `MlirBackend` and `MlirConfig`; VIR to MLIR compilation entry; dialect overview |
| `src/backends/mlir/gpu.rs` | GPU kernel generation (`generate_gpu_kernel`, `generate_gpu_launch_wrapper`), memory spaces, optimization analyses, safety classification, toolchain detection, target resolution, device compatibility report |
| `src/backends/mlir/lowering.rs` | VIR to MLIR lowering: modules, functions, blocks, SSA name uniquification, casts |
| `src/backends/mlir/pipeline.rs` | `MlirPipeline` subprocess stages and `MlirToolchain` tool resolution |
| `src/backends/mlir/dialects.rs` | String emitters for arith, math, affine, memref, scf, cf, gpu, and llvm dialect ops |
| `src/backends/mlir/types.rs` | VIR type to MLIR type mapping (`vir_to_mlir_type`, memref and function type helpers) |
| `src/backends/mlir/arc_runtime.rs` | Extern declarations for ARC and libc runtime functions in emitted MLIR |
| `src/cli/backends.rs` | `run_with_mlir_gpu` orchestration, interpreter fallback, per-target pass pipeline |
| `src/toolchain/config/mod.rs` | `ExecutionBackend::Gpu` variant, `GpuTarget` enum and aliases, GPU fields of `RuntimeConfig` |
| `src/toolchain/source_build.rs` | Source build of MLIR tools with CUDA/ROCm dialects, NVVM probe |
| `docs/gpu/gpu-guide.md` | User guide: flags, pipeline details, target matrix, limitations and roadmap |
| `docs/gpu/gpu-implementation.md` | Implementation notes and phase history |

## Entry points for modification

**Adding a new GPU target.** Add a variant to `GpuTarget` in `src/toolchain/config/mod.rs` along with its `from_str` aliases and `as_str`. Extend `resolve_target` in `src/backends/mlir/gpu.rs` with an environment hint for auto-detection, add the target's pass set to `gpu_pass_pipeline` in `src/cli/backends.rs`, and add a `check_<vendor>` probe registered in `check_device_compatibility`. If the target needs a distinct translation dialect, enable it in the source build in `src/toolchain/source_build.rs` so the installed `mlir-translate` registers it.

**Extending the emitted dialects.** New operations start as string emitters in `src/backends/mlir/dialects.rs`, then get wired into `lower_instruction_ssa` in `src/backends/mlir/lowering.rs` for host code and `lower_block_gpu` in `src/backends/mlir/gpu.rs` for kernel bodies. New types go through `vir_to_mlir_type` in `src/backends/mlir/types.rs` (and `lower_vir_type` for the kernel path). New runtime intrinsics need both an emission and a verdict from `is_intrinsic_gpu_safe` to keep the safety gate honest.

**Promoting the backend to release builds.** Remove the four `#[cfg(debug_assertions)]` gates listed above once full kernel body lowering and NVVM/ROCDL translation pass end-to-end tests; the interpreter fallback and artifact dumping can stay as the safety net.

## Related pages

- [Execution backends](features--execution-backends) - where the GPU backend sits among the eleven backends
- [Intermediate representations](systems--intermediate-representations) - HIR, MIR, VIR, and LIR, the layers this backend consumes
- [Toolchain and self-update](systems--toolchain-and-update) - the pinned LLVM/MLIR download and source build
- [Standard library](features--standard-library) - `adesh_core`, the GPU-compatible stdlib layer
- [SIMD and parallel](features--simd-parallel) - CPU-side vector and parallel work, the `vector` dialect counterpart
- [MCP integration](features--mcp-integration) - the `adesh_gpu_check` tool
- [Memory safety](systems--memory-safety) - the ownership checks that run before any GPU lowering
