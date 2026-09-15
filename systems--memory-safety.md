# Memory safety

AdeshLang's headline property is compile-time memory safety with zero garbage collection. A unified safety pass validates ownership, borrowing, lifetimes, escapes, closure captures, concurrency, and drops on HIR before any backend runs, so a program that compiles cannot use-after-free, double-free, alias a mutable reference, race on shared state, or leak on an unreachable free path. Backends then execute the verified HIR with no runtime safety checks.

## The guarantee

Safety is a property of compilation, not execution. The pass suite in `src/parsing/` runs once on HIR, and every backend (interpreter, VM, JIT, AOT, WASM) trusts the result (`src/parsing/unified_safety_pass.rs` module docs). Concretely, the combined checks prevent:

- Use-after-free and double-free (borrow state, drop planning, RAII free injection).
- Use-after-move and double-move (ownership and move tracking).
- Free-while-borrowed and move-while-borrowed (`borrow_check.rs`).
- Mutable aliasing: many immutable borrows or one mutable borrow, never both.
- References outliving their referents, including across function and closure boundaries.
- Data races on shared state in `spawn`/thread contexts (Send/Sync enforcement).
- Reference cycles and leaks on paths that skip a required `free` (compile-time leak detection).

Two language rules make the model tractable. First, every value has exactly one owner and assignment moves by default; primitives and SIMD vectors are `Copy` and are bitwise-copied instead of moved (`src/parsing/ownership.rs`). Second, drops are deterministic: `drop_insertion.rs` plans a drop event for every owned value at scope, return, or region exit, and the RAII transform injects matching `free` calls at the AST level (`src/memory/raii/mod.rs`, run before HIR lowering). There is no GC and no reference counting on the common path; `share`/`strong`/`weak` ARC is opt-in for cases that genuinely need shared ownership.

## Safety pipeline

```mermaid
flowchart TD
    S[Source text] --> L[Lexer tokens]
    L --> P[Parser AST]
    P --> R[RAII transform<br/>src/memory/raii]
    R --> H[HIR lowering<br/>hir_lower.rs]
    H --> U[UnifiedSafetyPass<br/>src/parsing/unified_safety_pass.rs]
    U --> O[Ownership + move tracking]
    U --> B[CFG borrow checking<br/>cfg_borrow/]
    U --> LT[Lifetime validation]
    U --> IP[Interprocedural analysis]
    U --> CC[Closure capture validation]
    U --> CS[Send/Sync concurrency checks]
    U --> PR[Panic path + RAII validation]
    U --> IA[Integrated analysis<br/>compile_time_memory_safety/]
    O --> SAFE[Safe HIR]
    B --> SAFE
    LT --> SAFE
    IP --> SAFE
    CC --> SAFE
    CS --> SAFE
    PR --> SAFE
    IA --> SAFE
    SAFE --> BE[Backends: interpreter, VM, JIT, AOT, WASM]
    U -. errors .-> DIAG[LangError diagnostics<br/>file:line:col, Rust-style codes]
```

The pass runs in `src/cli/parsing.rs` on the run path: parse, apply the RAII transform, lower to HIR, run `check_memory_safety_compile_time_in`, then the legacy ownership/move/borrow/lifetime checks via `run_safety_passes_with_location` (`src/parsing/hir_passes.rs`) when `check_ownership`/`check_moves` are enabled. `adesh check` runs the same validation without executing (`src/main.rs`).

## The passes

Each pass below lives in `src/parsing/` and is driven by module doc comments in the file headers.

**`ownership.rs`** implements Rust-like ownership: a single owner per value, move-by-default semantics, Copy type classification (all numeric types, `Char`, `Null`, `Bool`, and SIMD vectors), and a live ownership context that records each variable's state (`Owned`, `Moved`, `BorrowedImmut`, `BorrowedMut`) plus active borrows per scope. It also flags variables that need ARC (`needs_arc`) or that escape their scope and therefore need heap allocation (`escaping_vars`). It exposes `check_ownership` and `check_move_semantics` entry points used by the unified pass.

**`borrow_check.rs`** tracks per-variable borrow state (`BorrowState`: owned, borrowed, mutably borrowed, moved, freed) and rejects free-while-borrowed, move-while-borrowed, use-after-free, mutable-borrow-while-borrowed, and mismatched borrow states at control-flow joins. Simple functions without branching use a linear pass; functions with `if`/`while`/`for-in`/`try-catch` are dispatched to the CFG analysis.

**`cfg_borrow/`** is the CFG-based borrow checker. `cfg.rs` builds a basic-block CFG from HIR with block kinds for entry, conditional branches, loop headers and exits, break/continue, return, and try/catch. `dataflow.rs` runs worklist-based forward dataflow with fixpoint iteration (capped at 1000 iterations) that propagates `CfgBorrowState` through the graph and merges predecessor states at join points (`merge.rs`), reporting errors with rich diagnostics (`errors.rs`). The same directory contains phase 2 work in progress: `mir.rs` (SSA-form MIR with phi nodes), `places.rs` (place-based tracking with union-find alias resolution), and `state_vec.rs` (dense indexed storage for borrow states).

**`ownership_enhanced.rs`** adds a CFG-aware move tracker on top of the existing HIR and CFG infrastructure. `CfgMoveTracker` detects `UseAfterMove` and `DoubleMove` violations while walking typed statements, using the place tracking from `safety_hir_adapter.rs`.

**`lifetime_tracking.rs`** gives references explicit lifetimes: a numeric lifetime with `'static` as lifetime 0, function signatures that carry parameter and return lifetimes, an outlives constraint graph, elision rules for common cases, and last-use positions that enable non-lexical lifetimes. It enforces that references never outlive their referents and that returned references do not point at locals.

**`interprocedural.rs`** validates memory safety across function boundaries by recording borrow/lifetime contracts per function signature and checking reference escaping through return values, cross-function borrow relationships, and closure capture lifetimes. Its error variants (`ReferenceEscape`, `ClosureCaptureEscape`, `LifetimeMismatch`, `ReturnLocalReference`) carry help text suggesting owned returns or `share`/`strong` when multiple references are needed.

**`closure_capture.rs`** classifies every captured variable as move capture (takes ownership), borrow capture (shared reference), or mutable borrow capture (exclusive reference), tracks the lifetime of each captured reference, and validates the capture against the closure's lifetime. It rejects captures after move and captures that make borrowed references outlive the closure.

**`escape_analysis.rs`** classifies reference escape into five contexts (`Local`, `Closure`, `AsyncTask`, `Global`, `ThreadBoundary`) and enforces that references cannot escape a closure when the referent is local, closures capturing mutable references stay exclusive, async tasks require Send + Sync, and global or cross-thread escape requires `'static`. The escaping-variable results also steer the stack-versus-heap allocation decision.

**`drop_insertion.rs`** is the drop planner. Given ownership and borrowing information it emits a conservative `DropPlan` with one `DropEvent` per owned value at `ScopeExit`, `Return`, or `RegionExit`, ordered LIFO within each scope, and can render a debug report of the planned drop order. It knows the stdlib registered names so builtins are not incorrectly dropped.

**`unsafe_pointer_tracking.rs`** tracks raw pointers and enforces that they appear only inside `unsafe` blocks. It records provenance (via `safety_hir_adapter.rs` place tracking), rejects raw pointers used outside unsafe blocks (`RawPointerOutsideUnsafe`), and rejects pointers escaping into safe contexts (`EscapeToSafeContext`).

**`compile_time_memory_safety/`** is the integrated analyzer that the unified pass calls last. Its submodules build an ownership graph over functions, classes, and statements (`ownership.rs`), validate borrowing rules per function with active-borrow tracking (`borrow.rs`), check lifetimes including class methods (`lifetime.rs`), detect data races by scanning variables accessed mutably from multiple spawn/thread contexts (`detection.rs`), and run reference-cycle detection for leaks. It also enforces Send/Sync through `crate::types::traits::TraitChecker`. It exposes `check_memory_safety_compile_time` thin wrappers used by the CLI and the compile-error regression tests.

**`unified_safety_pass.rs`** is the umbrella pass that bundles the phases into one verdict. `UnifiedSafetyPass::analyze` runs eight phases in order: ownership analysis, CFG borrow checking, lifetime validation, interprocedural analysis, closure capture validation, concurrency safety (Send/Sync), panic path and RAII validation, and the integrated `CompileTimeMemorySafety` analysis. Each phase's errors are normalized into `SafetyError` variants carrying Rust-style codes (E0382, E0499, E0502, E0597, E0515, E0277, E0373, E0525) and collected into a `SafetyPassResult` with an `is_safe` flag, warnings, and analysis statistics. Any error fails compilation; success means the HIR is safe for every backend. On the production run path the driver (`check_ownership_and_parse_in` in `src/cli/parsing.rs`) gates through the integrated `CompileTimeMemorySafety` analysis (`check_memory_safety_compile_time_in`, always) plus the location-carrying checks in `hir_passes.rs` (when `check_ownership`/`check_moves` are on, which is the default); `UnifiedSafetyPass::analyze` is the full-suite entry and is currently exercised by `benches/benchmarks.rs`.

## How the passes compose

The standalone passes (`ownership.rs`, `borrow_check.rs`, `lifetime_tracking.rs`, `interprocedural.rs`, `closure_capture.rs`, `escape_analysis.rs`) each prove one local property with their own entry points. `hir_passes.rs` runs a subset (ownership, move semantics, borrows, lifetimes) with source-location diagnostics on the normal run path. The `UnifiedSafetyPass` layers all of these together and adds the two properties no single local pass can prove: cross-cutting cycle/leak and data-race detection, plus panic path and RAII validation. The role of the unified pass is to make "memory safe" a single yes/no compilation outcome rather than a collection of pass flags. The `cfg_borrow/` CFG machinery backs the borrow phase for functions with branching control flow, while `compile_time_memory_safety/` re-checks ownership, borrowing, and lifetimes at module scope (including class methods) and adds the concurrency and cycle checks.

## How `unsafe` is contained

Unsafe operations are walled off rather than forbidden. `unsafe_pointer_tracking.rs` requires raw pointers to originate in `unsafe` blocks and prevents them from leaking into safe code. At runtime, the heap escape hatch lives in `src/backends/common/heap/mod.rs`, re-exported as `crate::backends::unsafe_heap` from `src/backends/mod.rs`. The interpreter and VM use it for `alloc`/`free` and typed pointer load/store: pointers are opaque handles XOR-obfuscated with a per-process secret, every allocation is registered with its state (`Alive` with size, element size, and owner thread, or `Freed`), loads and stores are bounds-checked against the recorded size, arena-style regions pair `begin_region`/`end_region`, and debug builds poison freed memory with `0xDE`.

Complementing that, `src/backends/common/leak/mod.rs` is a CFG-based static leak detector: it builds a control-flow graph per function and requires every `alloc` to have a matching `free` on every path, including early returns, loop exits, and exception handlers, reporting `PointerNotFreedOnPath`, `DoubleFree`, and `UseAfterFree`.

## Diagnostics

Safety errors reach users as `LangError`-style text with clickable `file:line:col` locations. The `compile_time_memory_safety/error.rs` module defines the `CompileTimeMemoryError` variants (`UseAfterMove`, `UseAfterFree`, `DoubleFree`, `BorrowConflict`, `PotentialDataRace`, and more) and formats them using `crate::parsing::error::{format_caret, format_clickable_location, ownership_help}` with language-accurate help that recommends `share`/`strong`/`weak` or restructuring. The unified pass emits Rust-style codes plus the pass name. `adesh check` (`src/main.rs`) runs semantic indexing, type checking, and `cli_impl::check_ownership_and_parse_in`, then prints "Syntax, semantics, type check, and memory safety validation passed" or exits 1 with the errors. The language server surfaces the same diagnostics live in editors: `als/src/lib.rs` advertises real-time ownership-error diagnostics, and `als/src/semantic_tokens.rs` and `als/src/inlay_hints.rs` add ownership and borrow-state highlighting and hints.

## Tests that pin the guarantees

- `tests/borrow_error_test.rs` drives `check_memory_safety_compile_time` directly on HIR and asserts that borrow conflicts, double moves, and use-after-move are rejected with the expected messages.
- `tests/memory_safety/` holds `.adesh` fixtures with names that state the property: `borrow_conflict.adesh`, `double_free.adesh`, `free_while_borrowed.adesh`, `use_after_move.adesh`, and a `valid_operations.adesh` control case.
- `tests/borrow/borrow_checker_tests.rs` exercises the `BorrowContext` state machine: multiple shared borrows are allowed, shared blocks a mutable borrow, and a mutable borrow blocks shared.
- `tests/ownership.rs` pins the runtime `OwnershipTracker`/`BorrowHandle` behavior: shared borrows prevent moves, releases restore mobility, and `mark_moved` makes values invalid.
- `tests/arc_tests.rs` and `tests/production_memory_safety_tests.rs` pin the ARC side of safety: `strong_count`/`weak_count`/`is_alive` semantics, weak references not keeping payloads alive, weak-based cycle breaking in tree/graph structures, deterministic RAII drop ordering, and multiple concurrent readers with a single mutator.
- `tests/memory_allocator.rs` and `tests/adesh_alloc_integration.rs` cover the runtime allocators (static OOM behavior, dynamic growth) and the `adesh_alloc` standard-library layer that the safety model relies on.

## Key source files

| File | Purpose |
| --- | --- |
| `src/parsing/unified_safety_pass.rs` | Single orchestration point: runs all eight safety phases on HIR and returns `SafetyPassResult` |
| `src/parsing/ownership.rs` | Ownership rules, Copy types, move semantics, `needs_arc`/`escaping_vars` analysis |
| `src/parsing/borrow_check.rs` | Borrow state enforcement: free/move-while-borrowed, use-after-free, mutable aliasing |
| `src/parsing/cfg_borrow/` | CFG construction and forward dataflow borrow checking, with SSA/MIR phase 2 in progress |
| `src/parsing/lifetime_tracking.rs` | Lifetime parameters, outlives graph, elision, non-lexical lifetimes |
| `src/parsing/interprocedural.rs` | Cross-function borrow and lifetime contracts, reference escape detection |
| `src/parsing/closure_capture.rs` | Move/borrow/mutable-borrow capture classification and validation |
| `src/parsing/escape_analysis.rs` | Reference escape classification across closures, async, threads, globals |
| `src/parsing/drop_insertion.rs` | Drop planning at scope, return, and region exits (LIFO per scope) |
| `src/parsing/unsafe_pointer_tracking.rs` | Raw pointer provenance and `unsafe` block enforcement |
| `src/parsing/compile_time_memory_safety/` | Integrated ownership graph, borrow, lifetime, data-race, and cycle analysis with clickable diagnostics |
| `src/parsing/hir_passes.rs` | `run_safety_passes_with_location`, the run-path safety runner |
| `src/cli/parsing.rs` | Runs safety checks before any backend on the run path |
| `src/backends/common/heap/mod.rs` | Unsafe heap escape hatch: state-tracked, bounds-checked pointer handles |
| `src/backends/common/leak/mod.rs` | CFG-based leak detection: alloc/free pairing on all paths, double free, use after free |
| `src/parsing/error.rs` | `LangError` and diagnostics formatting for safety errors |

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `SafetyPassResult` / `SafetyError` | `src/parsing/unified_safety_pass.rs` | Compilation outcome: safe flag, typed errors with Rust-style codes, warnings, stats |
| `UnifiedSafetyPass` | `src/parsing/unified_safety_pass.rs` | Orchestrator holding every analyzer and running the eight phases |
| `CompileTimeMemorySafety` | `src/parsing/compile_time_memory_safety/mod.rs` | Integrated analyzer: ownership graph, borrow validation, data race and cycle detection |
| `BorrowState` / `CfgBorrowState` | `src/parsing/borrow_check.rs`, `cfg_borrow/mod.rs` | Per-variable borrow state (owned, borrowed, mutably borrowed, moved, freed) |
| `CfgBorrowChecker` / `ControlFlowGraph` | `src/parsing/cfg_borrow/` | Basic-block CFG and worklist fixpoint dataflow for borrow propagation |
| `OwnershipContext` | `src/parsing/ownership.rs` | Live ownership map, active borrows, scope depth, ARC/escape flags |
| `EscapeContext` / `EscapeClass` | `src/parsing/escape_analysis.rs` | Escape destination classification for references |
| `Lifetime` / `FunctionSignature` | `src/parsing/lifetime_tracking.rs` | Numeric lifetimes, `'static`, and per-function borrow/lifetime contracts |
| `DropPlan` / `DropEvent` | `src/parsing/drop_insertion.rs` | Deterministic drop schedule at scope/return/region exits |
| `UnsafePointerTracker` | `src/parsing/unsafe_pointer_tracking.rs` | Raw pointer provenance and unsafe-block enforcement |
| `CompileTimeMemoryError` | `src/parsing/compile_time_memory_safety/error.rs` | Typed safety errors with clickable `file:line:col` formatting |

## Integration points

- The safety pass runs after HIR lowering and before backend selection, so every [execution backend](features--execution-backends) gets verified HIR with no additional checks (see the pipeline diagram in the module doc of `src/parsing/unified_safety_pass.rs`).
- `RuntimeConfig.check_ownership` and `check_moves` (`src/toolchain/config/mod.rs`) gate the legacy ownership and move checks on the run path; the integrated compile-time analysis always runs.
- The RAII transform (`src/memory/raii/mod.rs`) runs at the AST stage, before HIR lowering, so drop behavior is baked into the IR that safety passes see.
- Leak and heap tooling lives under `src/backends/common/` so all backends share it via `crate::backends::unsafe_heap` and `leak_detector`.
- For the front-end context (lexer, parser, AST to HIR) see [Parsing](systems--parsing).

## Entry points for modification

- To add a new borrow or ownership rule, modify the owning pass: move rules in `src/parsing/ownership.rs` or `src/parsing/ownership_enhanced.rs`, CFG transfer rules in `src/parsing/cfg_borrow/dataflow.rs`, and add a test in the style of `tests/borrow_error_test.rs`.
- To add a new standalone pass, create it in `src/parsing/`, register it in `src/parsing/mod.rs`, and choose the wiring that matches its role: a run-path check belongs in `CompileTimeMemorySafety::analyze` (`src/parsing/compile_time_memory_safety/mod.rs`) or in `run_safety_passes_with_location` (`src/parsing/hir_passes.rs`); a whole-suite check belongs in `UnifiedSafetyPass::analyze` (`src/parsing/unified_safety_pass.rs`) with a `SafetyError` code.
- To add diagnostics or improve messages, extend `CompileTimeMemoryError` in `src/parsing/compile_time_memory_safety/error.rs` and reuse `LangError`/`format_clickable_location` formatting.
- To change drop placement, modify `DropPlanner` in `src/parsing/drop_insertion.rs` or the RAII AST transform in `src/memory/raii/mod.rs` (the latter is documented on the [Memory management](systems--memory-management) page).
