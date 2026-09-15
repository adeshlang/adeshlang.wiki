# Execution backends

AdeshLang runs the same `.adesh` source on eleven execution backends: an interpreter, several JIT engines, a bytecode VM, AOT native compilation, WebAssembly emission, and a debug-only MLIR GPU path. The backend picks how the program runs, never what the program means. Compile-time type checking, ownership checking, borrow checking, and memory safety analysis all run before any backend is invoked, and the testing framework enforces that every backend produces the same results for the same input.

## One language, eleven targets

The compiler pipeline is shared. Source goes through the lexer, parser, AST, HIR, safety passes, semantics, typesystem, and VIR before reaching the backend layer (see [Intermediate representations](systems--intermediate-representations)). Backends consume that shared IR, so none of them re-parses or re-validates the program. The set of backends is defined by the `ExecutionBackend` enum in `src/toolchain/config/mod.rs`:

```rust
Interpreter   // default, most compatible
Jit           // JIT compilation using the LIR executor
NativeJit     // native machine code via Cranelift
Mixed         // hybrid: JIT first, interpreter fallback
Safe          // no JIT, maximum safety checks
Bytecode      // bytecode VM execution
AdaptiveJit   // speculative optimization with deopt
TieredJit     // multi-tier JIT with promotion
Aot           // ahead-of-time native compilation
Wasm          // WebAssembly backend
Gpu           // MLIR GPU backend, debug builds only
```

## The eleven backends

| Backend | CLI flag(s) | What it does | When to use it |
| ------ | ----------- | ------------ | -------------- |
| Interpreter | (default), `--interpreter`, `--interp` | Executes the program directly from the AST/HIR with instant startup, baseline speed (the docs call it 1x) | Development, debugging, scripts, tests |
| JIT | `--jit` | Lowers to LIR and executes it in a JIT context with recursion optimizations (TCO, memoization, trampolining). The docs position it at 10-20x the interpreter | Balanced production workloads |
| NativeJIT | `--native-jit`, `--jit-native`, `--njit` | Cranelift generates real machine code at runtime, executed through function pointers. The docs claim 100-200x, and their Fibonacci benchmark measures 232x | Compute-heavy, loop-bound programs |
| Mixed | `--mixed`, `--hybrid` | Runs the JIT path first and falls back to the interpreter if JIT fails (`src/main.rs` dispatch) | Programs where JIT coverage is uncertain |
| Safe | `--safe` | The interpreter with every compile-time safety check and the safe preset (16 MB stack ceiling, no JIT) | Untrusted input, maximal compatibility |
| Bytecode | `--bytecode`, `--bc`, `--vm` | Compiles to a `.adeshbc` bytecode file and executes it on the register VM in `src/execution/vm/`. The docs claim 5-8x | Portable deployment without source |
| AdaptiveJIT | `--adaptive`, `--adaptive-jit`, `--ajit` | Speculative optimization with type feedback, hidden classes, inline caches, and deoptimization when assumptions break | Dynamic-typed, long-lived sessions |
| TieredJIT | `--tiered`, `--tiered-jit`, `--tjit` | Promotes functions from interpreter (T0) to baseline JIT (T1) to optimizing JIT (T2) by execution frequency | Long-running services that amortize JIT cost |
| AOT | `--aot`, `--aot-native` | Cranelift compiles the program to a standalone native executable which is then run. The docs claim 100-200x, 244x on their Fibonacci benchmark | Shipping binaries with no runtime startup |
| Wasm | `--wasm` | Emits a `.wasm` module and runs it with `wasmtime` when installed, otherwise falls back to the interpreter | Web and sandboxed-runtime targets |
| Gpu | `--gpu` (debug builds only) | Lowers VIR to MLIR and drives the installed MLIR toolchain to produce a GPU binary for CUDA, ROCm, Vulkan, or Metal | Experimental GPU compute |

Two generic flags also choose a backend by name: `--backend <name>` accepts the `ExecutionBackend::from_str` names (`interpreter`, `jit`, `native-jit`, `mixed`, `safe`, `bytecode`, `adaptive`, `tiered`, `aot`, `wasm`, and, in debug builds, `gpu`), and `--opt O0` through `--opt O3` (or `-O0` to `-O3`) set the optimization level.

## How backend selection works

Selection flows through three files:

1. `src/toolchain/cli/args.rs` maps each flag (`--jit`, `--native-jit`, `--aot`, and so on) to an `ExecutionBackend` value on the `RuntimeConfig`. The `--wasm` flag on the `run` command selects the Wasm backend; with an argument, `--wasm <module>` instead registers a WASM module as an import for the program (`config.wasm_modules`).
2. `src/main.rs` runs the compile-time checks, then matches on `parsed.config.backend` and dispatches to the corresponding runner.
3. The runners in `src/cli/backends.rs` (`run_with_interpreter`, `run_with_jit`, `run_with_native_jit`, `run_with_adaptive_jit`, `run_with_tiered_jit`, `run_with_bytecode`, `run_with_aot`, `run_with_wasm`, and the debug-only `run_with_mlir_gpu`) each call into the backend implementation under `src/backends/`.

```mermaid
flowchart LR
    Flags["CLI flags: --jit, --native-jit, --aot, ..."] --> Enum["ExecutionBackend\nsrc/toolchain/config/mod.rs"]
    Enum --> Dispatch["Backend match\nsrc/main.rs"]
    Dispatch --> Interp["Interpreter / Safe\nrun_with_interpreter"]
    Dispatch --> Jit["JIT / Mixed\nrun_with_jit"]
    Dispatch --> Nj["NativeJIT\nrun_with_native_jit"]
    Dispatch --> Adj["AdaptiveJIT\nrun_with_adaptive_jit"]
    Dispatch --> Tj["TieredJIT\nrun_with_tiered_jit"]
    Dispatch --> Bc["Bytecode VM\nrun_with_bytecode"]
    Dispatch --> Aot["AOT\nrun_with_aot"]
    Dispatch --> Wasm["Wasm\nrun_with_wasm"]
    Dispatch --> Gpu["Gpu (debug builds)\nrun_with_mlir_gpu"]
    Interp --> Runners["src/cli/backends.rs"]
    Jit --> Runners
    Nj --> Runners
    Adj --> Runners
    Tj --> Runners
    Bc --> Runners
    Aot --> Runners
    Wasm --> Runners
    Gpu --> Runners
```

Whichever backend wins, `src/cli/parsing.rs` runs first: `check_ownership_and_parse_in` performs lexing, parsing, compile-time phase execution, the RAII transform, compile-time memory safety analysis, and ownership and borrow checking. The comment in that file states the contract: checks happen before any backend execution, and once they pass, all backends are guaranteed memory-safe. See [Memory safety](systems--memory-safety) for the analysis itself.

## Presets and tuning

`RuntimeConfig` in `src/toolchain/config/mod.rs` ships four factory presets:

- `RuntimeConfig::default()` - Interpreter backend, `O1`, full recursion optimization.
- `RuntimeConfig::development()` - Interpreter, `O0`, no recursion optimization, verbose, debug output and FFI tracing enabled.
- `RuntimeConfig::production()` - JIT backend, `O3`, full recursion optimization, buffered stdout.
- `RuntimeConfig::safe()` - Safe backend, `O1`, no recursion optimization, 16 MB stack ceiling.

Recursion optimization is separately selectable with `RecursionOptMode` (`Full`, `Tco`, `Memo`, `JitInline`, `None`), mapped to `RecursionOptConfig` in `src/backends/jit/optimizations/recursion.rs` via `RecursionOptMode::to_config`. The CLI exposes it through `--fast-recursion`, `--no-recursion-opt`, and `--recursion-opt=<mode>`.

## The JIT family

`src/backends/jit/` contains four engines plus shared pieces:

- **JIT** (`src/backends/jit/cranelift/`) - the balanced engine. It lowers HIR to LIR (or through MIR/VIR to LIR via the bridge in `src/backends/common/vir_lir_bridge.rs`) and executes it in `JitContext` with the recursion optimizer wired in. The VIR path is selected with the `ADESH_USE_VIR` environment variable; LIR is the default.
- **NativeJIT** (`src/backends/jit/native/`) - the real-codegen engine. `NativeJitCompiler` in `src/backends/jit/native/compiler.rs` builds a `cranelift_jit::JITModule`, compiles each function to machine code, and hands out function pointers through `NativeJitContext` (`src/backends/jit/native/context.rs`). String constants live in a data section, and `print` support is provided by C helpers in `src/backends/jit/native/print_helpers.c`. The docs in `docs/NATIVE_JIT_AND_INTERPRETER.md` claim sub-10 ms compilation per function (5-7 ms average) and, in `docs/backends-guide.md`, a 100-200x speedup over the interpreter with a 232x measurement on Fibonacci (0.045 s versus 10.5 s interpreted). Array access is specialized by `src/backends/jit/array_ops/mod.rs`: inline type guards, bounds-check elimination when the type is statically known, and deoptimization to a slow path otherwise.
- **TieredJIT** (`src/backends/jit/tiered/`) - three tiers: T0 interpreter for cold code, T1 baseline JIT, T2 optimizing JIT. `TieredJitContext` promotes functions by execution frequency using `TierThresholds`, and the thresholds tighten with the optimization level (at O3 a function reaches the optimizing tier after 20 calls).
- **AdaptiveJIT** (`src/backends/jit/adaptive/`) - adds speculation to the tier structure. `AdaptiveJitContext` tracks function profiles (`src/backends/jit/adaptive/adaptive_impl/profiling.rs`), records assumptions that can be invalidated (`adaptive_impl/speculation.rs`), keeps hidden classes for fast property access (`adaptive_impl/hidden_class.rs`), and caches call sites in inline caches (`adaptive_impl/inline_cache.rs`). Deoptimization points and on-stack replacement are tracked in `AdaptiveJitStats`. The module documents its design as inspired by V8 TurboFan and HotSpot C2.

The JIT engines all consume the shared LIR, builtins registry, and heap helpers under `src/backends/common/`, and recursion optimizations live in `src/backends/jit/optimizations/` (TCO, memoization for pure functions, trampolining, JIT inlining hints).

## The AOT story

`--aot` compiles the program to a native executable before running it. The work is split across `src/backends/aot/`:

- `src/backends/aot/cranelift/mod.rs` - lowers LIR to Cranelift and emits object code through `cranelift_object::ObjectModule`. `AotOptions` carries the optimization level, target triple, and output format, and `aot_compile_with_options` drives it. `src/backends/aot/object_gen.rs`, `abi.rs`, `symbols.rs`, and `module_linking.rs` provide the surrounding object generation, ABI, symbol table, and cross-module dependency support.
- `src/backends/aot/linker/mod.rs` - the platform linker driver. Given a `LinkerConfig` with an output type (executable, shared library, or static library) and target triple, it invokes the platform linker with the right startup objects and entry points. `src/backends/aot/static_linker.rs` is the in-process fallback linker with relocation support.
- `src/backends/aot/runtime_bridge.rs` - the ABI that compiled binaries use to call back into the Rust runtime. Complex values (arrays, objects, strings) are stored as handles with `aot_store_value` and resolved with `aot_get_value` (falling back to the ARC manager in `src/execution/runtime_core/interpreter/arc_bridge.rs`), and printing goes through `aot_print_with_options`. These functions, plus the `adesh_rt_arc_*` ARC helpers, are re-exported at the crate root in `src/lib.rs` so static-linkable referenced symbols exist.
- `lib/adesh_aot_runtime.c` - the C support library for AOT output. It provides RAII-based allocation metadata tracking that Cranelift-generated code calls into, with debug-mode allocation records (compiled separately with `gcc -c` and linked with the AOT binary).
- `src/backends/aot/cache.rs` - the incremental compilation cache. It stores hashes and artifacts under `.adesh_cache/aot` in the working directory, and `CacheLookupResult` distinguishes a full hit (skip compile and link), an object hit (skip to linking), or a miss.

The CLI surfaces AOT through `adesh run --aot`, `adesh build`, and `adesh compile-aot` with output formats for executables, shared libraries, static libraries, and object files plus cross-compilation targets (see the AOT section of `docs/backends-guide.md`).

## The WASM story

There are two separate WASM-related efforts:

- **Compiling `.adesh` to `.wasm`.** The `Wasm` backend in `src/backends/wasm/` emits a binary wasm module: `src/backends/wasm/compiler.rs` generates instructions, `src/backends/wasm/encoder.rs` packs them into the binary format, and `src/backends/wasm/instructions.rs` defines the opcode set. `compile_to_file` and `write_js_loader` are the entry points, and `src/backends/wasm_backend/linker.rs` handles loading and linking modules. `--wasm` compiles and then runs the module with `wasmtime` if it is installed, falling back to the interpreter when no runtime is present. Additional WASM modules can be imported into the program with `--wasm <module>`, stored on `config.wasm_modules`.
- **Compiling the interpreter to wasm.** `crates/adesh-wasm/src/lib.rs` builds the interpreter itself for `wasm32`, exporting C-ABI functions (`adesh_wasm_alloc`, run/check/format entry points with in-memory stdout/stderr capture) for the [Web editor](apps--web-editor).

## The GPU path

`Gpu` is a debug-only backend (`#[cfg(debug_assertions)]` on the enum variant, the `--gpu` flag, and `ExecutionBackend::from_str`). `run_with_mlir_gpu` in `src/cli/backends.rs` lowers the program to VIR, produces MLIR through the `MlirBackend` in `src/backends/mlir/`, and drives a four-step pipeline (`gpu-kernel-outlining`, LLVM dialect lowering, MLIR-to-LLVM-IR translation, assembly, and linking) using the toolchain detected by `src/backends/mlir/gpu.rs`. `--gpu-target` picks among CUDA, ROCm, Vulkan, Metal, or Auto, and grid, block, and shared-memory sizes are configurable. If the toolchain is missing or a pipeline step fails, the program falls back to the interpreter. The details live in [GPU compute](features--gpu-compute).

## Direct VIR lowering

Alongside the LIR-based backends, `src/backends/lowering/` lowers VIR straight to backend forms: `vir_to_interpreter.rs`, `vir_to_bytecode.rs`, and `vir_to_cranelift.rs`, plus the Phase 7 executors `interpreter_executor.rs` and `bytecode_executor.rs`. `src/backends/interpreter_backend/engine.rs` runs VIR opcodes in a self-contained engine, and `src/backends/llvm/lowering.rs` provides MLIR-to-LLVM lowering used by the MLIR pipeline. Backends that consume VIR directly implement the `VirBackend` trait in `src/backends/common/vir_adapter.rs` (`compile_module`, `compile_function`, `execute_function`).

## Semantic parity

Parity is enforced in two layers:

- The unified runtime ABI in `src/runtime/abi/` defines arithmetic, comparison, conversion, and versioning operations that every backend routes through. `tests/backend_semantic_equivalence.rs` exercises those ABI operations directly and asserts the expected results, which pins down coercion and floating-point behavior for all backends.
- The test runner in `src/testing/mod.rs` supports a backend matrix. `--backend-check` enables it: each test runs against `all_execution_backends()` (Interpreter, JIT, NativeJIT, Bytecode, Mixed), and the results are collected in a `BackendMatrix` rendered as an ASCII table by `render_backend_matrix_ascii`, with inconsistencies flagged. `tests/jit_features.rs` and `tests/native_jit_tests.rs` add JIT- and NativeJIT-specific coverage, including semantic parity with the interpreter.

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/toolchain/config/mod.rs` | `ExecutionBackend` enum, `GpuTarget`, `OptLevel`, `RecursionOptMode`, `RuntimeConfig` and the default/development/production/safe presets |
| `src/toolchain/cli/args.rs` | Maps CLI flags and `--backend <name>` to `ExecutionBackend`, `--opt`/`-O*` to `OptLevel` |
| `src/main.rs` | Runs compile-time checks, matches `ExecutionBackend`, dispatches to the runner |
| `src/cli/backends.rs` | `run_with_*` runner for every backend, including interpreter fallbacks |
| `src/cli/parsing.rs` | `check_ownership_and_parse_in`: memory safety, ownership, and borrow checks before any backend |
| `src/backends/mod.rs` | Wires the backend modules together and re-exports common infrastructure |
| `src/backends/common/vir_adapter.rs` | `VirBackend` trait for backends that consume VIR directly |
| `src/backends/common/lir/` | Shared low-level IR consumed by the JIT and AOT families |
| `src/backends/jit/cranelift/` | The JIT engine and its `jit_run_with_stats_and_config` entry point |
| `src/backends/jit/native/` | NativeJIT: Cranelift `JITModule` codegen, contexts, and C print helpers |
| `src/backends/jit/tiered/` | TieredJIT: T0/T1/T2 promotion logic and thresholds |
| `src/backends/jit/adaptive/` | AdaptiveJIT: speculation, hidden classes, inline caches, deoptimization |
| `src/backends/jit/optimizations/recursion.rs` | Recursion optimization pack (TCO, memoization, trampolining) |
| `src/backends/jit/array_ops/mod.rs` | Type-specialized array operations for the baseline JIT tier |
| `src/backends/aot/cranelift/mod.rs` | Cranelift AOT codegen and `aot_compile_with_options` |
| `src/backends/aot/linker/mod.rs` | Platform linker driver for executables, shared, and static libraries |
| `src/backends/aot/runtime_bridge.rs` | C-callable ABI that AOT binaries use to reach the Rust and ARC runtime |
| `src/backends/aot/cache.rs` | Incremental compile cache under `.adesh_cache/aot` |
| `lib/adesh_aot_runtime.c` | C support library with allocation tracking for AOT output |
| `src/backends/wasm/` | `.adesh` to wasm: compiler, encoder, instructions |
| `src/backends/wasm_backend/linker.rs` | WASM module loading and linking |
| `crates/adesh-wasm/src/lib.rs` | Interpreter built to wasm for the web editor |
| `src/backends/lowering/` | Direct VIR lowering (`vir_to_interpreter`, `vir_to_bytecode`, `vir_to_cranelift`) |
| `src/backends/interpreter_backend/engine.rs` | `InterpreterEngine`: executes VIR opcodes directly |
| `src/execution/bytecode/` | Bytecode compilation (`compile_to_file_v2`) |
| `src/execution/vm/` | The bytecode VMs: v1 stack machine and v2 register machine |
| `src/runtime/abi/` | Unified runtime ABI operations shared by the backends |
| `src/testing/mod.rs` | `all_execution_backends()` and the `BackendMatrix` used by `--backend-check` |
| `tests/backend_semantic_equivalence.rs` | ABI-level semantic equivalence tests |
| `tests/jit_features.rs`, `tests/native_jit_tests.rs` | JIT and NativeJIT feature and parity tests |

Related reading: [Adesh CLI](apps--adesh-cli) for running flags, [Execution engine](systems--execution-engine) for interpreter and VM internals, [Intermediate representations](systems--intermediate-representations) for the IR pipeline, [GPU compute](features--gpu-compute) for the MLIR backend, [Web editor](apps--web-editor) for the wasm interpreter build, [Memory management](systems--memory-management) for the ARC and heap model the backends share, and the performance notes in `docs/backends-guide.md`.

## Entry points for modification

Adding a new execution backend touches these places:

1. Consume the shared IR. Implement the `VirBackend` trait in `src/backends/common/vir_adapter.rs`, or add a direct lowering in `src/backends/lowering/` following `vir_to_cranelift.rs`.
2. Register the backend. Add a variant to the `ExecutionBackend` enum and a matching name in `ExecutionBackend::from_str` in `src/toolchain/config/mod.rs`.
3. Expose it on the CLI. Map a flag to the new variant in `src/toolchain/cli/args.rs`, add a `run_with_*` function in `src/cli/backends.rs`, and add a dispatch arm in `src/main.rs`.
4. Wire the module. Declare it in `src/backends/mod.rs`.
5. Prove parity. Add the variant to `all_execution_backends()` in `src/testing/mod.rs` so `--backend-check` covers it, and add an integration test in `tests/` following the pattern of `tests/native_jit_tests.rs`.

The existing backends share the builtins registry, heap helpers, and LIR machinery in `src/backends/common/`, so a new backend reuses those rather than reimplementing them.
