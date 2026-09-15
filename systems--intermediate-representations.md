# Intermediate representations

AdeshLang compiles through a ladder of intermediate representations: a typed high-level IR (HIR) after parsing, a memory-safety-annotated IR (MIR), a backend-neutral SSA IR (VIR), and a typed low-level SSA IR (LIR) that the JIT and AOT backends consume. Which rungs a program actually crosses depends on the execution backend: the interpreter walks the AST directly, the JIT family lowers HIR to LIR by default and only routes through MIR and VIR when the `ADESH_USE_VIR` path is enabled, and the MLIR GPU pipeline always goes through MIR and VIR.

## The ladder

```mermaid
flowchart TD
    AST[AST<br/>src/parsing/ast.rs] --> HIR[HIR<br/>src/parsing/hir.rs]
    HIR --> SAFE[Safety passes on HIR<br/>src/parsing/unified_safety_pass.rs]
    AST -. default interpreter .-> INTR[Tree-walking interpreter<br/>src/execution/runtime_core]
    HIR -->|lower_hir_to_mir| MIR[MIR<br/>ownership, borrows, drops, ARC]
    HIR -->|hir_to_lir, default for JIT/AOT| LIR[LIR<br/>SSA, typed values]
    MIR -->|lower_mir_to_vir| VIR[VIR<br/>SSA, explicit memory and ARC ops]
    VIR --> BRIDGE[VirToLirBridge<br/>src/backends/common/vir_lir_bridge.rs]
    BRIDGE --> LIR
    LIR --> JIT[JIT and AOT backends<br/>cranelift, native, tiered, adaptive]
    VIR --> DIRECT[Direct VIR lowering<br/>src/backends/lowering/]
    VIR --> MLIRB[MLIR backend and GPU pipeline<br/>src/backends/mlir/]
    VIR --> INTB[Interpreter backend<br/>src/backends/interpreter_backend/]
```

One caveat about the diagram: `src/ir/hir/` contains a copy of the HIR definitions, but `src/ir/mod.rs` does not declare it as a module, so it is not the live definition. The HIR that everything compiles against is `src/parsing/hir.rs`, which `src/ir/mod.rs` re-exports as `crate::ir::hir` alongside `hir_lower` and `hir_passes`.

## HIR

HIR is the typed, structured representation produced from the AST by `ast_to_hir` in `src/parsing/hir_lower.rs`. Its module doc positions it as maintaining language semantics while being easier to analyze and lower. The types in `src/parsing/hir.rs` mirror the language: `HirExpr` covers literals through borrows, derefs, `share`, `downgrade`, `alloc`/`free` in unsafe blocks, `move`, casts, matches, and async forms; `HirStmt` covers declarations, assignments with move flags, control flow, class definitions, imports, regions, defers, and unsafe blocks; `HirType` includes the fixed-width numerics, memory-model types (`Borrow`, `Shared`, `Weak`), and array kinds (dynamic, fixed, raw).

Two consumers matter most. The safety pass suite runs here (see [Memory safety](systems--memory-safety) for the passes; the front end that builds HIR is on the [Parsing](systems--parsing) page). And every lowering path starts from HIR: `lower_hir_to_mir`, `hir_to_lir`, and the dump tooling all take `HirModule` as input.

## MIR

MIR, in `src/ir/mir/`, is where compile-time memory safety becomes explicit. Its module doc states the contract: ownership tracking, borrow checking, lifetime inference, move-semantics enforcement, drop insertion and ordering, and ARC insertion all happen in MIR, after which "all memory safety is guaranteed. Backends never perform memory safety checks."

`lower_hir_to_mir` in `src/ir/mir/lower.rs` (the largest file in the module) runs six phases in order:

1. Initial lowering: HIR statements and expressions to MIR blocks, with defers inlined at scope exit in LIFO order via a `defer_scopes` stack, so there is no runtime defer stack.
2. Borrow analysis: `BorrowAnalysis` scans for locals that are simultaneously borrowed and mutated or moved. The module doc of `borrow_analysis.rs` notes this is a secondary validation; the primary borrow checking runs earlier at the HIR level.
3. Lifetime inference: `LifetimeInference::infer_module`.
4. Drop insertion: `DropInsertion::insert_drops` materializes explicit drop points.
5. ARC insertion: `ArcInsertion::insert_arc_ops` adds clone and drop operations where shared ownership requires them.
6. Ownership graph validation, backed by `OwnershipGraph` (`ownership_graph.rs`), which tracks ownership nodes, transfer and borrow edges, and active borrows per program point.

The data model is Rust-MIR-like: `MirModule` carries functions, globals, type definitions, and a module-level ownership graph; `MirFunction` has parameters and locals annotated with `OwnershipKind`, closure captures with `CaptureKind`, and a function-level ownership graph; `MirBlock` holds statements and a terminator; `MirStatement` covers assignments, drops, ARC operations, calls, and storage liveness; `MirOperand` distinguishes `Move`, `Copy`, and `Constant`; `MirPlace` with projections (`Field`, `Index`, `Deref`, `Downcast`) locates memory; `MirTerminator` covers returns, branches, integer switches, calls with cleanup blocks, and drops with unwind paths. `validate.rs` provides `validate_mir` for structural checks.

## VIR

VIR, in `src/ir/vir/`, is the backend-neutral SSA layer. Its module doc lists the design points: SSA form with phi nodes, backend neutrality across JIT, AOT, bytecode, interpreter, and MLIR, explicit memory operations (`Alloc`, `Free`, `Load`, `Store`, `LoadLocal`, `StoreLocal`), explicit ARC operations (`ArcIncrement`, `ArcDecrement`, `ArcClone`, `ArcDrop`), explicit drops, and no borrow checking because MIR already did it. High-level constructs are gone; structs and enums remain, and generics arrive monomorphized.

`lower_mir_to_vir` in `src/ir/vir/lower.rs` builds SSA: it interns string constants in a pool, maps MIR locals to SSA value ids, tracks per-block predecessor and assignment sets, and inserts `VirPhi` nodes where control-flow joins require them. `types.rs` defines `VirType`; `validate.rs` provides `validate_vir`; `pretty_print.rs` implements `Display` for `VirModule`, which is what `--dump-vir` prints.

The instruction set (`VirInstruction`) is explicit and flat: constants, memory, ARC, drop, integer and float arithmetic and comparisons, casts and bitcasts, aggregate construction and access (structs, arrays, tuples, objects), enum construction with discriminants and payloads, calls, and an `Intrinsic` set covering memory operations, atomics (`AtomicCAS`, `AtomicAdd`), math, bit counting, and `SizeOf`/`AlignOf`. Terminators are `Return`, `Jump`, `Branch`, `Switch`, and `Unreachable`.

## LIR

LIR, in `src/backends/common/lir/`, is the SSA, block-structured IR for JIT and AOT compilation, operating on typed values. `mod.rs` defines `LirType` (`I8` through `I128`, `U8` through `U128`, `F32`, `F64`, `Bool`, `Ptr`, `Void`) and `LirInst`: typed constants including `ConstBigInt` for arbitrary precision, typed arithmetic (`AddI64`/`AddF64` and the rest), typed comparisons, var load/store with a `var_map` so backends can find parameters by name, function references with captured-variable names and async flags, and module namespace loads. `lower/core.rs` implements `hir_to_lir`, the direct HIR-to-LIR lowering re-exported through `src/backends/lir_lower`.

## Two routes through the middle end

The JIT family supports two compilation routes, and the selection is more subtle than the module docs suggest:

- The LIR route lowers HIR directly to LIR and compiles that. This is what the code actually does by default: `src/backends/jit/native/mod.rs`, `src/backends/jit/cranelift/cranelift_impl/api.rs`, the tiered and adaptive JITs all read `ADESH_USE_VIR` and `unwrap_or(false)`, and the native JIT's comment is explicit that "LIR path is the default — VIR path silently drops ARC, match, and other expressions via its catch-all `_ => 0` fallback in MIR lowering." (Some doc comments in the same files still claim VIR is on by default; the code disagrees.)
- The VIR route lowers HIR to MIR, MIR to VIR, and then either bridges back to LIR with `VirToLirBridge` (`src/backends/common/vir_lir_bridge.rs`, which maps VIR value and block ids onto LIR and is the intended migration path so backends can move to direct VIR consumption gradually) or feeds VIR straight to a VIR-native consumer.

Selection happens through the `ADESH_USE_VIR` environment variable (set `1` or `true` for the VIR route) and the `--use-lir` CLI flag (`src/toolchain/cli/args.rs`), which sets `config.use_lir` and makes the runner force `ADESH_USE_VIR=0` before spawning the JIT (`src/cli/backends.rs`). The `VirBackend` trait in `src/backends/common/vir_adapter.rs` defines the interface backends implement to consume VIR directly: `compile_module`, `compile_function`, and `execute_function` with associated types for compiled modules, functions, and runtime values, plus a shared `BackendError`.

## Direct VIR lowering

`src/backends/lowering/` is the Phase 2.4.1 infrastructure that skips LIR entirely, per its module doc: "direct lowering from VIR to specific backend representations, bypassing the intermediate LIR layer." It provides `VirToBytecode` (`vir_to_bytecode.rs`), `VirToCranelift` (`vir_to_cranelift.rs`), and `VirToInterpreter` (`vir_to_interpreter.rs`), plus the Phase 7 executors: `BytecodeVM`/`BytecodeInstr` (`bytecode_executor.rs`) and `InterpreterExecutor` with `ExecutionContext` and `InterpreterValue` (`interpreter_executor.rs`). A shared `LoweringError` and `LoweringStats` (functions, blocks, instructions, values, time) support all three paths.

## Optimization passes

`src/ir/optimizations/` holds the VIR optimization framework, built to run before backend lowering and, per its module doc, to eliminate duplicated optimization logic across backends. The `VirOptimization` trait requires a name, an `apply(&mut VirModule) -> OptResult<bool>` returning whether anything changed, and an `enabled_at(OptLevel)` gate. `OptimizationPipeline::new(level)` registers `ConstantFolding`, `ConstantPropagation`, `CommonSubexpressionElimination`, and `DeadCodeElimination` at every level, and adds `Inlining` at `OptLevel::Aggressive` or above. `optimize` then iterates the pass list to a fixpoint, capped at 10 iterations. The levels (`None`, `Basic`, `Aggressive`, `Maximum`, mirroring O0-O3) map to the backend tiers in the doc comments: interpreter and debug at O0, the bytecode VM at O1, native JIT at O2, AOT at O3.

The framework and all five passes are complete and unit-tested, but nothing outside `src/ir/optimizations/` imports the pipeline yet: no backend or CLI path runs it. Wiring it into the VIR route before backend lowering is the obvious integration point.

## Parallel and SIMD IR

`src/ir/parallel/` is the compile-time representation for parallel execution. `analysis.rs` provides `ParallelLoopAnalyzer::check_independence`, which returns an `IterationIndependence` verdict: whether iterations are independent, the sets of read and written variables, whether there is a reduction, and whether the body has side effects. `cost_model.rs` and `transform.rs` complete the module.

`src/ir/simd/` is the architecture-neutral SIMD layer, lowered to native vector instructions via the Cranelift and LLVM backends. `types.rs` defines `SimdType`, `SimdElement`, and `SimdIsa`; `instructions.rs` defines `SimdBlock`/`SimdInst`; `vectorize.rs` is the auto-vectorization pass (`AutoVectorizer::vectorize_loop` returns a strategy, a SIMD block, remainder iterations, and a diagnostic); `cost_model.rs` holds the vectorization cost model and execution strategies; `lowering.rs` lowers to a `SimdLoweringTarget` chosen by `detect_host_isa`, which probes the host at runtime (AVX-512, AVX2, AVX, SSE4.2 on x86-64, with ARM paths behind cfg).

## Dump tooling

`DumpOptions` in `src/toolchain/config/mod.rs` holds the switches: `dump_ast`, `dump_hir`, `dump_mir`, `dump_lir`, `dump_vir`, `dump_mlir`, `dump_bytecode`, `dump_cfg`, `dump_all`, and the `write_*_file` options for directing dumps to files. The CLI flags live in `src/toolchain/cli/args.rs`: `--dump-ast`, `--dump-hir` (alias `--dump-ir`), `--dump-mir`, `--dump-lir`, `--dump-vir`, `--dump-mlir`, `--dump-bytecode` (alias `--dump-bc`), `--dump-cfg`, `--dump-all`, and the `--dump-*-write [file]` variants that default to `output.ast.adesh`, `output.hir.adesh`, `output.lir.adesh`, `output.cfg.adesh`, `output.vir`, and `output.mlir`.

`dump_ir` in `src/cli/ir_utils.rs` implements the printing: it re-parses the source, then walks the ladder on demand, printing AST and HIR debug dumps, lowering to LIR for the LIR dump, building per-function CFGs from HIR (`CfgBuilder` from `src/parsing/cfg_borrow/cfg.rs`) for the CFG dump, and for VIR running `convert_hir_to_vir` (`MirModule::from_hir` then `VirModule::from_mir`) and printing the pretty printer output. The MLIR dump goes further: `generate_mlir_from_hir` lowers HIR to MIR to VIR and then into MLIR text through `src/backends/mlir/lowering.rs`, mapping the CLI opt level and GPU settings (grid, block, shared memory) into `MlirConfig`. The MIR dump is a summary (module, functions with parameter, local, and block counts, globals) printed from the GPU MLIR pipeline in `src/cli/backends.rs`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/ir/mod.rs` | IR facade: declares `mir`, `vir`, `optimizations`, `parallel`, `simd`; re-exports HIR and passes from `src/parsing/` |
| `src/parsing/hir.rs` | The live HIR definitions (re-exported as `crate::ir::hir`) |
| `src/parsing/hir_lower.rs` | `ast_to_hir`, the AST to HIR lowering |
| `src/ir/mir/mod.rs` | MIR data model with ownership annotations |
| `src/ir/mir/lower.rs` | `lower_hir_to_mir`: six-phase lowering with safety analysis |
| `src/ir/mir/borrow_analysis.rs` | Secondary borrow validation on MIR |
| `src/ir/mir/lifetime_inference.rs` | Implicit lifetime inference |
| `src/ir/mir/drop_insertion.rs` | Explicit drop point insertion |
| `src/ir/mir/arc_insertion.rs` | ARC clone/drop operation insertion |
| `src/ir/mir/ownership_graph.rs` | Ownership nodes, edges, and active-borrow tracking |
| `src/ir/vir/mod.rs` | VIR data model: modules, SSA blocks, phi nodes, instructions |
| `src/ir/vir/lower.rs` | `lower_mir_to_vir`: SSA construction with phi insertion and string interning |
| `src/ir/vir/pretty_print.rs` | VIR `Display` used by `--dump-vir` |
| `src/ir/vir/validate.rs` | `validate_vir` structural checks |
| `src/ir/optimizations/mod.rs` | `VirOptimization` trait and `OptimizationPipeline` (O0-O3, fixpoint iteration) |
| `src/ir/parallel/` | Parallel loop independence analysis, cost model, transform |
| `src/ir/simd/` | Architecture-neutral SIMD IR: types, instructions, auto-vectorizer, host ISA detection |
| `src/backends/common/lir/mod.rs` | LIR types and instructions |
| `src/backends/common/lir/lower/core.rs` | `hir_to_lir`, the direct HIR to LIR lowering |
| `src/backends/common/vir_adapter.rs` | `VirBackend` trait and `BackendError` for direct VIR consumption |
| `src/backends/common/vir_lir_bridge.rs` | `VirToLirBridge` for VIR-route JIT compilation |
| `src/backends/lowering/` | Direct VIR lowering to bytecode, Cranelift, and interpreter, with executors |
| `src/cli/ir_utils.rs` | `dump_ir` and the dump implementations for AST, HIR, LIR, CFG, VIR, MLIR |
| `src/toolchain/config/mod.rs` | `DumpOptions` with the dump flags and file targets |

## Integration points

- HIR is the meeting point with the safety passes (`src/parsing/unified_safety_pass.rs` and friends, documented on [Memory safety](systems--memory-safety)) and with the [Semantics](systems--semantics) and [Type system](systems--type-system) front-end analyses, which run on AST rather than the IR.
- The JIT and AOT backends pick their route per the `ADESH_USE_VIR`/`--use-lir` selection described above; the dispatch among backends and their flags is documented on [Execution backends](features--execution-backends).
- The default interpreter executes the AST directly and never touches this ladder, which keeps it the semantic reference (see [Execution engine](systems--execution-engine)).
- The MLIR and GPU pipeline consumes VIR (`src/backends/mlir/lowering.rs`, driven from `src/cli/backends.rs`); the interpreter backend (`src/backends/interpreter_backend/engine.rs`) runs VIR as operator lists on a simulated heap.
- `--dump-*` flags flow from `src/toolchain/cli/args.rs` into `DumpOptions` and out through `src/cli/ir_utils.rs`, making every rung of the ladder inspectable without a debugger.

## Entry points for modification

- To add a language construct to the compiled path, the ladder order is: HIR types in `src/parsing/hir.rs`, lowering in `src/parsing/hir_lower.rs`, then MIR lowering in `src/ir/mir/lower.rs`, VIR lowering in `src/ir/vir/lower.rs`, and finally LIR lowering in `src/backends/common/lir/lower/core.rs` if the construct must reach the default JIT route. Note the native JIT's warning that MIR lowering currently has a catch-all fallback, so anything added only to HIR and LIR will silently diverge on the VIR route.
- To add an IR optimization, implement `VirOptimization` in a new file under `src/ir/optimizations/`, register it in `OptimizationPipeline::new`, and gate it with `enabled_at`; wiring the pipeline into the VIR route is currently missing and is the natural next step.
- To add a backend instruction set change, edit the `VirInstruction`/`VirTerminator` enums in `src/ir/vir/mod.rs`, then update `src/ir/vir/lower.rs`, the validators, and every consumer: the bridge (`src/backends/common/vir_lir_bridge.rs`), the direct lowerers (`src/backends/lowering/`), and the MLIR lowering.
- To change MIR safety lowering, the phase order lives in `lower_hir_to_mir` in `src/ir/mir/lower.rs`; the individual analyses are separate files in `src/ir/mir/`. Policy changes (what is an error) usually belong in the HIR-level passes instead, per [Memory safety](systems--memory-safety).
- To add a dump target, extend `DumpOptions` and the `should_dump_*` helpers in `src/toolchain/config/mod.rs`, add the flag in `src/toolchain/cli/args.rs`, and implement the printing in `src/cli/ir_utils.rs` following the existing stages.
- To extend SIMD or parallel IR, `src/ir/simd/` and `src/ir/parallel/` are self-contained modules re-exported from `src/ir/mod.rs`; cost-model changes belong in their `cost_model.rs` files.
