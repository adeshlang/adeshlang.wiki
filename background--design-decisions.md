# Design decisions

AdeshLang's architecture is a set of deliberate choices: no garbage collector, memory safety proven before execution, one language feeding eleven backends, and a toolchain that downloads its pinned dependencies instead of shipping them. This page records each major decision with the evidence that survives in the code and docs, and marks the spots where the recorded rationale is thin and the reasoning is inferred. [Lore](lore) covers when these decisions appeared; this page is the why.

## Zero-GC, with safety proven before execution

The headline claim in `Readme.md` is "Rust-grade compile-time memory safety without a garbage collector", and the consolidated README in `docs/CHANGELOG_AND_META.md` gives the stated reason in one line: zero garbage collection for deterministic performance. `src/lib.rs` states the runtime contract the same way: "Deterministic, GC-free execution with compile-time safety validation before running any backend." The consolidated README also promises "Rust-like safety without explicit lifetime annotations", which is the other half of the pitch: the safety model aims for Rust-grade guarantees without Rust-grade annotation burden (lifetimes are inferred; see `src/ir/mir/lifetime_inference.rs`).

The enforcement lives in the HIR-level safety pipeline: the production driver gates through `src/parsing/compile_time_memory_safety/` (plus the location-carrying checks in `src/parsing/hir_passes.rs`), while `src/parsing/unified_safety_pass.rs` bundles all eight phases as the full-suite entry. It centralizes the safety analysis at the HIR level, before any backend runs: ownership analysis, CFG-based borrow checking, lifetime validation, move tracking, interprocedural analysis, closure capture validation, Send/Sync trait checking, and panic path and RAII validation. Its module doc states the guarantee plainly, that all checks must pass before backend selection and a failed check is a compilation error. `src/ir/mir/mod.rs` states the downstream contract: "After MIR passes, all memory safety is guaranteed. Backends never perform memory safety checks." `docs/status-and-roadmap.md` calls this the mandatory compile-time safety gate, the "trust point".

Details: [Memory safety](systems--memory-safety), [Memory management](systems--memory-management).

## ARC as a first-class language feature

Zero-GC still leaves the shared-ownership problem, and AdeshLang's answer is to make reference counting part of the language surface rather than a library detail. The keywords `share`, `strong`, and `weak` are language syntax: `tests/arc_tests.rs` exercises `share x = { id: 1 };`, `weak w = x;`, and introspection through `x.strong_count()` and `x.weak_count()`. The machinery lives in the `adesh_alloc` stdlib layer (`src/stdlib/adesh_alloc/arc.rs`, `src/stdlib/adesh_alloc/weak.rs`), which `docs/ARCHITECTURE_AND_DESIGN.md` describes as using ARC, atomic reference counting, with no garbage collection.

The compiler participates too: `src/ir/mir/arc_insertion.rs` is a MIR pass that inserts ARC semantics where the analysis requires them, so explicit user-written ARC and compiler-inserted ARC meet in the same analysis. The ARC operations also cross the AOT boundary through a stable runtime ABI: `src/lib.rs` re-exports the `adesh_rt_arc_*` and `adesh_rt_weak_*` functions from `src/execution/runtime_core/arc_bridge.rs` so that compiled code can call them.

The docs state the mechanism but not the argument for making ARC first-class syntax. The reasoning appears to be that with no runtime collector, shared ownership has to be visible enough for the compiler to prove sound, and a runtime-counted type with weak references buys deterministic drops where a tracing collector would buy latency instead.

Details: [Language surface](features--language-surface), [Memory management](systems--memory-management).

## Eleven backends, one set of semantics

The `ExecutionBackend` enum in `src/toolchain/config/mod.rs` defines eleven variants: Interpreter, Jit, NativeJit, Mixed, Safe, Bytecode, AdaptiveJit, TieredJit, Aot, Wasm, and (debug builds only) Gpu. `Readme.md` states the goal directly: write once, run on 11 execution backends, from the interpreter to Native JIT, AOT binaries, WebAssembly, and MLIR GPU acceleration, with guaranteed semantic parity. The old wiki glossary in `overview/glossary.md` phrases the guarantee as all eleven backends producing identical program behavior.

Why so many: `docs/ARCHITECTURE_DIAGRAM.txt` lists "Multi-target: GPU, Embedded, Server, Desktop" as a key feature, and `src/lib.rs` names portability as a design note. The backends are deployment targets, not dialects; the how a program runs is a runtime choice, and the what a program means is fixed upstream.

The parity guarantee has concrete machinery behind it. A unified runtime ABI (`src/runtime/abi`, tested by `tests/backend_semantic_equivalence.rs`) defines arithmetic, comparison, and coercion so that every backend computes the same results for the same operations. The in-language test framework in `src/testing/` has a backend matrix comparison mode (`--backend-check`) that runs the same tests across backends and compares results. Shared builtin implementations live in `src/backends/common/builtins/` (arrays, collections, comparison, datetime, environment, json, math, objects, promises, regex, strings, thread), so most builtins are written once and consumed by every backend.

Details: [Execution backends](features--execution-backends), [Execution engine](systems--execution-engine), [Testing infrastructure](systems--testing-infrastructure).

## The IR ladder: HIR, MIR, VIR, LIR

The compiler walks source through a ladder of intermediate representations. `src/ir/mod.rs` documents the layers: HIR (high-level IR from parsing, re-exported from `src/parsing`), MIR ("Memory IR with ownership/borrow analysis", compile-time memory safety), and VIR ("Value IR", a backend-neutral SSA form consumed by all backends). Below VIR sits LIR, the typed SSA form that `src/lib.rs` describes as the IR used by JIT and AOT. `docs/PHASE_AND_STATUS_REPORTS.md` renders the whole chain as HIR → MIR → VIR → bridge → LIR → JIT/Bytecode/Interpreter, and the per-backend entry points confirm it: `src/backends/lowering/vir_to_interpreter.rs`, `vir_to_bytecode.rs`, and `vir_to_cranelift.rs`, plus the shared `src/backends/common/vir_lir_bridge.rs`.

Why VIR as the backend entry: the stated design is that VIR is "backend-neutral" and "consumed by all backends" (`src/ir/mod.rs`), so no backend re-parses or re-validates a program and the semantics are frozen before any backend-specific code runs. That is the structural half of the parity guarantee above.

Why an SSA LIR for JIT and AOT: `src/lib.rs` states it as a performance decision, "SSA LIR enables JIT backends", with the interpreter on the other side of the trade, favoring clarity with profiling hooks. SSA form is the representation optimizing compilers want, and both native targets (Cranelift JIT and AOT) lower from it.

Why MIR exists as a separate layer: `src/ir/mir/mod.rs` gives it a single job, enforcing all memory safety guarantees at compile time, with passes for borrow analysis, lifetime inference, drop insertion, and ARC insertion. Concentrating memory analysis in one IR keeps the backends free of safety checks ("Backends never perform memory safety checks").

Details: [Intermediate representations](systems--intermediate-representations).

## Code generation: Cranelift, MLIR, wasmtime

The native code generation path is Cranelift, an in-process Rust library. `Cargo.toml` pulls the `cranelift` 0.110 family (codegen, frontend, module, object, jit, native), and the enum docs in `src/toolchain/config/mod.rs` label NativeJit as "true native code generation" via Cranelift and Aot as compilation via Cranelift. The implementations live under `src/backends/jit/` (with the adaptive, tiered, and native variants) and `src/backends/aot/` (with `cranelift_impl/`).

The GPU path is MLIR. `src/backends/mlir/` (dialects, pipeline, lowering, `gpu.rs`, arc_runtime) lowers VIR to MLIR and drives the installed MLIR toolchain to target CUDA (NVVM/PTX), ROCm (ROCDL), Vulkan (SPIR-V), or Metal, per the `GpuTarget` enum and `docs/gpu/gpu-guide.md`. The docs note a practical reason this path exists as it does: translating `gpu.module` to LLVM IR requires NVVM or ROCDL dialect plugins in `mlir-translate`, which stock LLVM builds do not include, so `adesh toolchain install --build-mlir-source` can build the pinned MLIR with those dialects enabled. MLIR is effectively the only realistic bridge from one language-level IR to vendor GPU stacks, and that appears to be why it was chosen; no doc states the argument in those words.

The WebAssembly path is wasmtime. `src/backends/wasm_backend/linker.rs` describes safe sandboxed execution via wasmtime for running emitted modules in-process, and `src/cli/backends.rs` also checks for a `wasmtime` binary on the host and falls back to the interpreter when none is found.

There is also an in-tree LLVM path: `src/backends/llvm/lowering.rs` implements direct VIR to LLVM IR lowering with JIT and AOT support (module doc, `src/backends/llvm/mod.rs`), and `SECURITY.md` describes AOT as "LLVM via supplied toolchain". The division of labor today appears to be: Cranelift generates the object code for AOT (`src/cli/aot_utils.rs` uses `CraneliftAotCompiler`), while the pinned external LLVM toolchain supplies the native linker (`lld`) that turns Cranelift's object files into executables, and the in-tree LLVM lowering is a separate codegen route.

Why Cranelift rather than emitting LLVM IR by hand everywhere: no doc states the reason. The structure suggests it: Cranelift is a Rust-native library, so the compiler builds without a C++ toolchain, and it is aimed at fast compilation, which suits runtime JIT work. Treat that reasoning as inferred.

Details: [GPU compute](features--gpu-compute), [Execution backends](features--execution-backends), [Toolchain and self-update](systems--toolchain-and-update).

## The interpreter first

`ExecutionBackend::Interpreter` carries the `#[default]` attribute in `src/toolchain/config/mod.rs`, with the doc comment "Standard interpreter (default, most compatible)". The default execution path is the tree-walking runtime, not a compiled one. `src/lib.rs` frames the split as interpreter favoring clarity with profiling hooks, which suits a language where the interpreter is also the reference implementation.

The interpreter is also the semantic reference point. `tests/backend_semantic_equivalence.rs` checks that interpreter arithmetic matches the unified ABI, and the backend matrix comparison in `src/testing/` diffs other backends against expected behavior. The docs do not spell out "compatibility and reference implementation" as the rationale, but "most compatible" is stated, and the likely reasoning is that a pure-Rust interpreter runs everywhere the library builds, including wasm32, while every compiled backend carries platform constraints.

Details: [Execution engine](systems--execution-engine), [Execution backends](features--execution-backends).

## A pinned toolchain that is downloaded and verified, not shipped

AdeshLang does not ship native LLVM binaries. `adesh toolchain install` downloads the pinned upstream toolchain, LLVM/Clang/LLD 23.1.1 from the official llvm-project releases plus MLIR tools for the GPU backend, verifies SHA-256 checksums from a pinned manifest, and installs it inside the AdeshLang installation directory. The pin lives in code at `src/toolchain/manifest.rs` (`LLVM_RELEASE_TAG = "llvmorg-23.1.1"`) and is mirrored in `installer/manifests/toolchain-manifest.json`; some prose docs (for example `docs/cli-guide.md`) still say 18.1.8 and are out of date. If the machine already has an LLVM toolchain of any version, nothing is downloaded and the existing one is reused.

Why download-and-verify instead of shipping: the docs emphasize "pinned" and checksums, which points at reproducibility, keeping AOT and GPU output stable across machines without committing large binaries to the repository. That rationale is inferred from the design rather than quoted.

Details: [Toolchain and self-update](systems--toolchain-and-update).

## The standard library in three layers

`docs/ARCHITECTURE_AND_DESIGN.md` and `docs/ARCHITECTURE_DIAGRAM.txt` describe the stdlib as three layers with explicit capability budgets:

| Layer | Requires | Provides |
| ----- | -------- | -------- |
| `adesh_core` (`src/stdlib/adesh_core`) | No allocator, no OS, no heap | Traits, iteration, slices, layout, intrinsics, ownership helpers |
| `adesh_alloc` (`src/stdlib/adesh_alloc`) | Heap, but OS-independent | ARC, weak references, allocator abstraction, Vec, String, HashMap, Box |
| `adesh_std` (`src/stdlib/adesh_std`) | OS services | I/O, networking, threads, time, async runtime, process, OS bindings |

The stated reason is in the principles list for `adesh_core`: no allocator, no OS dependencies, no heap allocations, usable "on GPU and in no_std environments", and the diagram labels layer 1 "GPU Compatible | Embedded Compatible | no_std". The split exists so the language's baseline vocabulary fits inside GPU and embedded budgets, with each layer opting into a larger environment.

Details: [Standard library](features--standard-library).

## Lint policy: style freedom, formatting enforced

`Cargo.toml` sets the workspace lint table to permissive: `[workspace.lints.clippy] all = "allow"` and `[workspace.lints.rust] warnings = "allow"`, with packages opting in through `[lints] workspace = true`. On top of that, `src/lib.rs` opens with the comment "Allow clippy warnings for intentional design choices and style preferences" and then carries about 90 crate-level `#![allow(clippy::...)]` lines, most with a one-phrase justification such as "Nested ifs are often more readable" or "Style preference".

What CI enforces is `cargo fmt --all -- --check` and `cargo clippy --workspace --all-targets --all-features -- -D warnings` (`.github/workflows/ci.yml`). The `-D warnings` flag re-enables everything the workspace table allowed, except the lints covered by the in-source allows, so the ~90-entry list in `src/lib.rs` is effectively the written style policy and the remainder is denied. The why is only stated obliquely (the lib.rs comment about intentional choices and style preferences), but the shape is clear: formatting is enforced, style judgment is not.

Details: [Pitfalls](background--pitfalls) for how this plays out in practice, [How to contribute](how-to-contribute--development-workflow) for the workflow.
