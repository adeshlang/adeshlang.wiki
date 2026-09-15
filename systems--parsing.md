# Parsing

The front end lives in `src/parsing/`: it turns `.adesh` source into tokens, an AST, and a typed HIR module, and it is where compile-time memory safety is proven before any backend runs. This page covers the lexing model, the recursive-descent parser and AST design, what HIR lowering adds and why, the decorator pipeline, the inventory of safety passes and how the driver orders them, and the `LangError` diagnostic format every stage reports through.

## Directory layout

```text
src/parsing/
├── mod.rs                    module map of the pipeline
├── lexer.rs                  tokens with line/col and full line text
├── ast.rs                    AST nodes, TokenKind, runtime Value
├── error.rs                  LangError and diagnostics formatting
├── parser/                   recursive-descent parser (13 files)
│   ├── mod.rs                submodule split and Parser re-export
│   ├── core.rs               Parser state, spans, token utilities
│   ├── declarations.rs       parse_program, imports, let/const/export
│   ├── functions.rs          fn declarations and decorator definitions
│   ├── classes.rs            class members and fields
│   ├── type_decls.rs         struct, enum, interface, extend, type alias
│   ├── type_annotations.rs   type annotation strings
│   ├── statements.rs         if, while, for, try-catch, region, defer
│   ├── expressions.rs        binary operators
│   ├── expressions_unary.rs  unary operators and ranges
│   ├── expressions_primary.rs primary expressions and calls
│   ├── literals.rs           template literals and match expressions
│   └── extern_ffi.rs         extern declarations and $cImport
├── ast_optimizer.rs          AST constant folding (WASM compile path)
├── hir.rs                    HIR types
├── hir_lower.rs              AST → HIR lowering
├── hir_passes.rs             pass runner, lifetime/escape analysis, folding
├── decorator_pipeline.rs     CompiledPipeline builder
├── decorator_compile.rs      decorator compile-time phase executor
├── decorator_registry.rs     pipeline cache keyed by hash
├── ownership.rs              ownership and move semantics
├── ownership_enhanced.rs     CFG-aware move tracker
├── borrow_check.rs           linear borrow state checker
├── borrow_inference.rs       parameter BorrowMode inference
├── lifetime_tracking.rs      lifetimes and function signature contracts
├── interprocedural.rs        cross-function borrow and lifetime analysis
├── closure_capture.rs        closure capture classification
├── escape_analysis.rs        reference escape analysis for closures/async
├── drop_insertion.rs         DropPlan scheduling
├── unsafe_pointer_tracking.rs raw pointer and unsafe-block enforcement
├── unified_safety_pass.rs    eight-phase umbrella pass
├── unused_warnings.rs        unused entity warnings
├── variance.rs               generic variance marks
├── safety_hir_adapter.rs     PlaceId/PlaceTracker shared abstraction
├── cfg_borrow/               CFG-based borrow checking
│   ├── mod.rs, cfg.rs, dataflow.rs, merge.rs, errors.rs   phase 1 (HIR)
│   └── mir.rs, places.rs, state_vec.rs, panic_paths.rs*   phase 2 (SSA)
└── compile_time_memory_safety/  integrated seven-phase analyzer
    └── mod.rs, ownership.rs, borrow.rs, lifetime.rs,
        detection.rs, error.rs, state.rs, utils.rs
```

The `*` marks `src/parsing/cfg_borrow/panic_paths.rs`, which exists on disk but is not declared in `src/parsing/cfg_borrow/mod.rs`, so it is not compiled. The canonical HIR is `src/parsing/hir.rs`; `src/ir/mod.rs` re-exports it, and the `src/ir/hir/` folder is an unregistered duplicate of `hir.rs` plus `hir_lower.rs`.

## Lexing model

`Lexer` in `src/parsing/lexer.rs` is a byte scanner. It skips a UTF-8 BOM, then `tokenize()` returns a `Vec<Token>` terminated by `TokenKind::Eof`. A `Token` carries `kind`, `lexeme`, the 1-based `line` and `col`, and `line_text`, the complete source line the token sits on. That last field is the span mechanism: `build_token()` and `make_error()` compute the column by locating the newline before the token start and the newline after the scan cursor, and capture the text between them. Every later stage can therefore render a snippet with a caret without re-reading the file. Lexical failures call `make_error()`, which builds a `LangError` with `ErrorKind::Lexical`, attaches an automatic hint via `with_auto_hints()`, and adds the file path when the lexer was configured with `with_file()` or `set_file()`.

Tokens include punctuators with maximal-munch multi-character operators (`**=`, `??=`, `~/`, `<<=`, `?.`), typed literal kinds (`TokenKind::U8Lit` through `TokenKind::F64Lit`, plus `BigIntLit` for the `n` suffix and `ComplexLit` for the `j` suffix, with the suffix excluded from the lexeme), `Template` for backtick strings, `DocComment` for `/** ... */` blocks with leading `*` decorations stripped, and `CImport` for the `$cImport` FFI directive. `//` and `#` comments are skipped. Raw strings (`r"..."` with optional `#` padding as in `r#"..."#`), char literals, string escapes including `\xNN` and `\u{...}`, numbers with `_` separators and exponents, and identifiers are all handled in dedicated scan functions. The `ident()` function maps keywords to their `TokenKind` variants; the table covers the core language (`fn`, `class`, `match`), the memory model (`share`, `strong`, `weak`, `alloc`, `free`, `region`, `defer`, `unsafe`), decorator phases (`compile`, `runtime`, `typecheck`, `emit`), OOP visibility, and test metadata (`test`, `ignore`, `expect_fail`), with `_` mapping to `Underscore` and everything else to `Identifier`.

`TokenKind` itself is defined in `src/parsing/ast.rs`. `DocComment` tokens are consumed and discarded by the parser (`src/parsing/parser/declarations.rs`); the documentation generator lexes sources again to collect them (`src/toolchain/docgen/mod.rs`).

## AST design

The AST in `src/parsing/ast.rs` is a direct surface-syntax tree. A program is `Vec<Stmt>`, and both `Stmt` and `Expr` pair a kind with a `Span` of `line`, `col`, and `line_text`, mirroring the token fields. Notable facts:

- `ExprKind` has around forty variants covering literals and variables; plain, compound, tuple-destructuring, and object-destructuring assignment; unary, binary, and logical operators; the ternary `Conditional`; `Range` and `Spread`; calls, `New`, optional chaining (`OptGet`, `OptCall`, `NonNull`, `Try`); member and index access (`Get`, `Set`, `Index`); collection literals (`Array`, `Tuple`, `Object`, `StructLiteral`, `SetLiteral`); function literals (`Fn` with an `Arc` body and async flag); `Await` and `Spawn`; `Match` over `Pattern`; `Format` for `${expr:spec}`; and `Cast` for `as`.
- `StmtKind` holds declarations: `Let` with export/const/readonly flags, `LetTuple` and `LetObject` destructuring, the ARC declarations `ShareDeclaration`, `StrongDeclaration`, and `WeakDeclaration` (wrapping `ShareDecl`, `StrongDecl`, `WeakDecl`), `TypeAlias`, `Struct`, `Enum`, `Interface`, `Class`, `Function`, `Decorator`, and `Extend` for adding methods to existing classes. Control flow covers `If`, `While`, `ForIn`, `TryCatch`, `Block`, `Break`, `Continue`, `Jump`, and `Return`. Imports cover `Import`, `ImportDefault`, `ImportNames`, the FFI pair `HeaderImport` and `ExternBlock`/`ExternFunction`, and `Region`, `UnsafeBlock`, and `Defer` complete the memory-model statements.
- `Function` carries generics (`type_params`), parameters with optional defaults and type annotations, an `Arc` body, a `Visibility`, and flags for async, static, abstract, constructor, getter, setter, operator, and unsafe, plus a `decorators` list and full test metadata (`is_test`, `test_ignore`, `test_expect_fail`, `test_timeout`).
- `ClassDecl` holds type parameters, `extends`/`implements`, methods, static methods, fields, abstract/sealed flags, and decorators. `ExternFunctionDecl` records the FFI symbol, parameter types, return type, and ABI string.
- `DecoratorDef` pairs a name and params with `DecoratorPhase` bodies: `Compile`, `Runtime`, `Typecheck`, or `Emit`, each holding an `Arc<Vec<Stmt>>`.
- Type annotations are stored as strings (`Option<String>` on lets and parameters) and parsed later; the `Value` enum in the same file doubles as the interpreter's runtime representation, which is why literal payloads use fixed-width variants like `Value::U8` alongside `Value::Number`.

The AST is deliberately permissive surface syntax: `x.y = 3` is `Get` plus `Set`, `share` is just a declaration form, and nothing records whether an assignment moves. That information gets manufactured in the next stage.

## HIR: what lowering adds

HIR in `src/parsing/hir.rs` exists because the safety passes need explicit memory semantics, not surface syntax. A `HirModule` is `{functions, classes, statements}`, and lowering makes the memory model first-class:

- `HirExpr` has dedicated `Borrow` (with an exclusive-access flag), `BorrowImmut`/`BorrowMut` (legacy forms), `Deref`, `Share`, `Downgrade`, `Alloc`, `Free`, and `Move` expressions; operators normalize from `TokenKind` to `BinOp`/`UnaryOp`.
- `HirStmt::Assign` carries `is_move`, `HirStmt::Let` carries `is_borrowed`, and `HirStmt::FunctionDef`/`HirFunction` carry `move_params` (indices of parameters that transfer ownership) plus the test metadata.
- `HirType` is a real type tree, including `Borrow(Box<HirType>, bool)`, `Shared`, `Weak`, `Simd`, `Promise`, `Function`, and every fixed-width integer and float.

`ast_to_hir(stmts, include_tests)` in `src/parsing/hir_lower.rs` does the lowering. With `include_tests` false, test functions are dropped for production builds (the `LoweredStmt::Skip` route). The lowering makes the ownership policy visible: a `share` or `strong` declaration wraps its initializer in `HirExpr::Share` so the checker knows the source value is not moved (a `strong` alias also marks the binding borrowed), and a `weak` declaration wraps it in `HirExpr::Downgrade`. `??=` desugars into an if-null assignment; other compound assignments were already expanded by the parser. Type annotation strings are converted to `HirType` by `type_from_annotation`.

## Decorator pipeline

Decorators are defined with phase syntax, `decorator name(params) { compile(fn) {...} runtime(call) {...} typecheck(fn) {...} emit(ir) {...} }`, parsed in `src/parsing/parser/functions.rs` into a `DecoratorDef`; the older single-body syntax becomes an implicit runtime phase, and `requires unsafe` is recorded. Applications (`@name` or `@name(args)` before a function, method, or class) are stored as `Expr`s in `Function.decorators`.

Execution splits by phase:

- `execute_compile_time_phases` in `src/parsing/decorator_compile.rs` runs right after parsing on the CLI path. It first collects all `StmtKind::Decorator` definitions, then executes `Typecheck` and `Compile` phases for each decorated function and method, applying built-in contract checks for known decorators (`@pure` must not be async and warns without a return type, `@memoize` warns without a typed return value) and validating the `requires unsafe` rule. Runtime and emit phases are skipped here.
- `PipelineBuilder::build_pipeline` in `src/parsing/decorator_pipeline.rs` flattens a function's applications into a `CompiledPipeline` of `PipelineStage`s in O(N), with compile stages ordered before runtime stages, a `pipeline_hash` for caching, plus `optimize_pipeline` and `validate_decorator_depth` helpers. `DecoratorRegistry` in `src/parsing/decorator_registry.rs` stores compiled pipelines keyed by that hash.
- `Runtime` phases are executed by the interpreter when calling decorated functions (`src/execution/runtime_core/interpreter_core.rs`). `Emit` phases are reserved for backend code generation and are not consumed by any backend today.

## Safety pass inventory

Each pass below lives in `src/parsing/`. The what-it-proves story, per-pass internals, and the guarantee as a whole are on the [Memory safety](systems--memory-safety) page; this is the front-end inventory.

| Pass | What it proves or does |
| --- | --- |
| `ownership.rs` | `check_ownership` and `check_move_semantics` enforce one owner per value, move-by-default with a Copy-type classification, and reject use-after-move, borrow-after-move, and multiple mutable borrows. Also reports `needs_arc` and `escaping_vars` sets. |
| `ownership_enhanced.rs` | `CfgMoveTracker` walks HIR statements with place tracking to find use-after-move and double-move; an enhancement layer over the same infrastructure as the CFG borrow checker. |
| `borrow_check.rs` | `BorrowChecker` tracks `BorrowState` per variable (owned, borrowed, mutably borrowed, moved, freed) and rejects free-while-borrowed, move-while-borrowed, and use-after-free; straight-line functions run a linear pass, branching ones dispatch to the CFG checker. |
| `borrow_inference.rs` | `infer_borrow_modes` derives `Move`, `SharedBorrow`, or `MutBorrow` per parameter from its `HirType`. |
| `lifetime_tracking.rs` | `LifetimeChecker` gives references numeric lifetimes (`'static` is 0), records per-function lifetime contracts in `FunctionSignature`, applies elision rules, and rejects references outliving referents or returns of local references. |
| `interprocedural.rs` | `InterproceduralAnalyzer` checks borrow and lifetime contracts across function boundaries: reference escape through return values and closure captures that outlive the closure. |
| `closure_capture.rs` | `ClosureCaptureAnalyzer` classifies each captured variable as move, borrow, or mutable-borrow capture and validates capture lifetimes against the closure's lifetime. |
| `escape_analysis.rs` | `EscapeAnalyzer` and `AsyncAnalyzer` classify reference escapes into `Local`, `Closure`, `AsyncTask`, `Global`, or `ThreadBoundary` contexts and enforce the matching rules (closures cannot capture references to locals, async tasks need Send + Sync, threads need `'static`). |
| `drop_insertion.rs` | `DropPlanner::plan` produces a LIFO `DropPlan` of `DropEvent`s at scope exit, return, or region exit; consumed by the LIR lowering (`src/backends/common/lir/lower/statements.rs`) and the unified pass's panic-path check. |
| `unsafe_pointer_tracking.rs` | `UnsafePointerTracker` requires raw pointers to be used only inside `unsafe` blocks and rejects them escaping into safe contexts. |
| `variance.rs` | `summarize_variance` computes conservative `Covariant`/`Contravariant`/`Invariant`/`Bivariant` marks from `HirType` trees, used by the Phase 3 return-variance summary. |
| `unused_warnings.rs` | `UnusedWarningPass::check_ast` finds unused variables, parameters, imports, functions, and classes with line:col warnings, honoring comment directives and CLI/env suppression. |
| `cfg_borrow/` | CFG-based borrow checking: `cfg.rs` builds a basic-block graph from HIR, `dataflow.rs` runs `CfgBorrowChecker` as a worklist fixpoint over `CfgBorrowState`, `merge.rs` defines join-point merges, `errors.rs` the diagnostics. `mir.rs`, `places.rs`, and `state_vec.rs` are the phase-2 SSA rewrite in progress. |
| `compile_time_memory_safety/` | `CompileTimeMemorySafety::analyze` is the integrated analyzer on the production run path, running seven phases: ownership graph, borrow validation, lifetime checks, data-race detection with Send/Sync via `crate::types::traits::TraitChecker`, memory-leak and cycle detection, the CFG borrow checker, and concurrency safety. `error.rs` defines `CompileTimeMemoryError` with clickable locations. |
| `unified_safety_pass.rs` | `UnifiedSafetyPass::analyze` is the umbrella entry that runs eight phases in order (ownership, CFG borrows, lifetimes, interprocedural, closures, concurrency, panic paths/RAII, then the integrated analyzer) and normalizes everything into `SafetyError`s with Rust-style codes. `validate_memory_safety` is the one-call wrapper. |

Two supporting files round this out. `safety_hir_adapter.rs` provides `PlaceId`, `BlockId`, and `PlaceTracker`, a shared place abstraction that the adapter-based passes (`ownership_enhanced.rs`, `unsafe_pointer_tracking.rs`) and `src/typesystem/references/mod.rs` build on. `hir_passes.rs` is the driver plus standalone analyses: `run_safety_passes_with_location`, `check_borrows` (a `BorrowContext` state machine), `validate_lifetimes`, `analyze_escapes`, constant folding (`fold_module_constants`), dead-code elimination, and the Phase 3 trio (`summarize_function_return_variance`, `infer_function_borrow_modes`, `plan_function_drops`) bundled by `run_phase3_passes`.

## How the passes compose

The driver is `check_ownership_and_parse_in` in `src/cli/parsing.rs`, called from most `adesh` commands via `src/main.rs`. Its order:

1. `strip_compile_directive` removes the `@compile` line (`src/cli/directives.rs`).
2. `Lexer::tokenize` then `Parser::parse_program` produce the AST.
3. `execute_compile_time_phases` runs decorator typecheck and compile phases.
4. Embedded builds reject heap allocation by scanning the AST (`src/cli/validation.rs`).
5. `transform_ast_with_raii` (`src/memory/raii/mod.rs`) injects LIFO `free` calls at every scope exit for allocated pointers.
6. `ast_to_hir(&ast, false)` lowers to HIR.
7. `check_memory_safety_compile_time_in` (`src/parsing/compile_time_memory_safety/mod.rs`) runs the integrated seven-phase analysis. This is the mandatory gate: once it passes, all backends are memory-safe.
8. `UnusedWarningPass::check_ast` emits warnings.
9. When `check_ownership` or `check_moves` is enabled, `run_safety_passes_with_location` (`src/parsing/hir_passes.rs`) runs the legacy checks in order: `check_ownership`, then `check_move_semantics`, then `check_borrows`, then `validate_lifetimes`, formatting failures as located `LangError`s (including related move-site notes). Without the flags, the driver notes legacy checking is disabled while compile-time checks stay active.

Other entry points skip steps. The AOT header generator (`src/cli/aot_utils.rs`) parses, lowers, and runs `run_safety_passes` directly. `src/cli/build.rs`, the JIT tiers, and `src/backends/common/lir/lower/mod.rs` call `ast_to_hir` themselves. The `UnifiedSafetyPass` is not on the default run path today; `benches/benchmarks.rs` exercises it as the full-suite entry. The semantic engine re-lexes and re-parses with `parse_program_recovering` (`src/semantics/engine.rs`, defined in `src/parsing/parser/declarations.rs`) so the language server gets partial ASTs plus collected errors instead of a hard failure.

## Error reporting with LangError

`LangError` in `src/parsing/error.rs` is the single error type for the whole pipeline. `ErrorKind` labels the stage: `Lexical`, `Parse`, `Type`, `Ownership`, `Compile`, `Lowering`, `Jit`, `Runtime`, `Io`, `User`. An error carries the message, 1-based position plus an optional end column (as a span via `SourceSpan`), the source line text, an optional file, a hint, a note, extra notes, an optional stable `code`, and `related` locations (`RelatedLocation`) such as "value moved here". Builders include `with_hint`/`with_help`, `with_note`, `push_note`, `with_code`, `with_related`, `with_file`, and `with_auto_hints`, which derives hints from the message (missing expression, missing semicolon, unterminated string, undefined variable, type mismatch).

`Display` renders Rust-style: a red `error[code]: message` or `Kind: message` header, a cyan `--> path:line:col` line (or `line N col M` without a file, via `format_clickable_location`), a gutter with the source line, a caret built by `format_caret` (span-length `^~~~`), each related location as its own snippet with a yellow caret and label, then `= note:` and `= help:` lines. If `line_text` is empty but a file is attached, the display reads the line back from disk. The `ownership_help` module generates the language's fix suggestions (use `share`/`strong`/`weak`, never `.clone()`), and `From` impls let `LangError` convert to and from `String` so runtime errors without positions still flow through the same channel.

## Front-end pipeline

```mermaid
flowchart TD
    SRC[.adesh source] --> DIR[strip @compile directive<br/>src/cli/directives.rs]
    DIR --> LEX[Lexer tokenize<br/>src/parsing/lexer.rs]
    LEX --> PAR[Parser parse_program<br/>src/parsing/parser/]
    PAR --> AST[AST Vec&lt;Stmt&gt;<br/>src/parsing/ast.rs]
    AST --> DC[decorator compile + typecheck phases<br/>src/parsing/decorator_compile.rs]
    DC --> RAII[RAII free injection<br/>src/memory/raii/mod.rs]
    RAII --> LOW[ast_to_hir<br/>src/parsing/hir_lower.rs]
    LOW --> HIR[HirModule<br/>src/parsing/hir.rs]
    HIR --> CTMS[integrated memory safety<br/>compile_time_memory_safety/]
    CTMS --> HP[ownership, moves, borrows, lifetimes<br/>src/parsing/hir_passes.rs]
    HIR --> HP
    HP --> SEM[semantic analysis + type checking<br/>src/semantics, src/typesystem]
    SEM --> BE[backends<br/>src/backends/]
```

`src/parsing/ast_optimizer.rs` (`optimize_program`) is an optional AST stage that folds constants, applies algebraic simplifications and strength reduction, and eliminates constant-condition dead code. The WASM compiler invokes it (`src/backends/wasm/compiler.rs`); the default CLI path does not, relying on the HIR-level folding in `hir_passes.rs` instead.

## Key abstractions

| Type or struct | File | One-line description |
| --- | --- | --- |
| `Token` / `Lexer` | `src/parsing/lexer.rs` | Byte scanner producing tokens with line, column, and full line text |
| `TokenKind` | `src/parsing/ast.rs` | Enum of every punctuator, keyword, and typed literal token |
| `Stmt` / `StmtKind`, `Expr` / `ExprKind`, `Span` | `src/parsing/ast.rs` | Surface-syntax tree; spans carry line, col, and line text |
| `Function`, `ClassDecl` | `src/parsing/ast.rs` | Declarations with generics, flags, decorators, and test metadata |
| `DecoratorDef` / `DecoratorPhase` | `src/parsing/ast.rs` | Decorator definition with compile, runtime, typecheck, and emit bodies |
| `Pattern`, `Value` | `src/parsing/ast.rs` | Match patterns; runtime value enum that also backs literals |
| `Parser` | `src/parsing/parser/core.rs` | Recursive-descent parser state with recursion limits and span recovery |
| `HirModule`, `HirStmt`, `HirExpr`, `HirType` | `src/parsing/hir.rs` | Typed IR with explicit borrow, share, alloc, free, and move semantics |
| `HirFunction` | `src/parsing/hir.rs` | Function IR with `move_params`, async flag, and test metadata |
| `ast_to_hir` | `src/parsing/hir_lower.rs` | Lowering entry; `include_tests` filters test functions |
| `run_safety_passes_with_location` | `src/parsing/hir_passes.rs` | Legacy pass runner with located diagnostics |
| `OwnershipContext` / `OwnershipError` | `src/parsing/ownership.rs` | Ownership state map and the move/borrow violation enum |
| `BorrowChecker` / `BorrowState` | `src/parsing/borrow_check.rs` | Per-variable borrow state machine and error set |
| `CfgBorrowChecker` / `ControlFlowGraph` | `src/parsing/cfg_borrow/` | Fixpoint dataflow borrow checking over a basic-block CFG |
| `LifetimeChecker` / `FunctionSignature` | `src/parsing/lifetime_tracking.rs` | Numeric lifetimes and per-function borrow/lifetime contracts |
| `InterproceduralAnalyzer` | `src/parsing/interprocedural.rs` | Cross-function contract validation |
| `ClosureCaptureAnalyzer` / `CaptureMode` | `src/parsing/closure_capture.rs` | Move, borrow, and mutable-borrow capture classification |
| `EscapeAnalyzer` / `EscapeContext` | `src/parsing/escape_analysis.rs` | Reference escape classification across closures, async, and threads |
| `DropPlanner` / `DropPlan` | `src/parsing/drop_insertion.rs` | LIFO drop schedule at scope, return, and region exits |
| `UnsafePointerTracker` | `src/parsing/unsafe_pointer_tracking.rs` | Raw pointer provenance and unsafe-block enforcement |
| `UnifiedSafetyPass` / `SafetyError` | `src/parsing/unified_safety_pass.rs` | Eight-phase umbrella pass with Rust-style error codes |
| `CompileTimeMemorySafety` / `CompileTimeMemoryError` | `src/parsing/compile_time_memory_safety/` | Integrated run-path analyzer and its typed, clickable errors |
| `PlaceId` / `PlaceTracker` | `src/parsing/safety_hir_adapter.rs` | Shared place abstraction for adapter-based safety passes |
| `PipelineBuilder` / `CompiledPipeline` / `DecoratorRegistry` | `src/parsing/decorator_pipeline.rs`, `src/parsing/decorator_registry.rs` | Decorator stage flattening, caching, and registry |
| `UnusedWarningPass` | `src/parsing/unused_warnings.rs` | Unused entity warnings with line:col precision |
| `LangError` / `ErrorKind` / `RelatedLocation` | `src/parsing/error.rs` | Diagnostics with caret snippets, related locations, hints, and codes |

## Key source files

| File | Purpose |
| --- | --- |
| `src/parsing/mod.rs` | Module map and doc overview of the pipeline |
| `src/parsing/lexer.rs` | Tokenizer with span-carrying tokens and lexical errors |
| `src/parsing/ast.rs` | AST nodes, `TokenKind`, decorator definitions, runtime `Value` |
| `src/parsing/parser/core.rs` | `Parser` state, spans, recursion limits, error formatting |
| `src/parsing/parser/declarations.rs` | `parse_program` and `parse_program_recovering` entry points |
| `src/parsing/parser/functions.rs` | Function and decorator definition parsing |
| `src/parsing/parser/literals.rs` | Template literals and match expressions |
| `src/parsing/ast_optimizer.rs` | AST-level folding and simplification (WASM path) |
| `src/parsing/hir.rs` | HIR type definitions |
| `src/parsing/hir_lower.rs` | `ast_to_hir` lowering with ownership annotations |
| `src/parsing/hir_passes.rs` | Pass runner plus lifetime, escape, folding, and Phase 3 analyses |
| `src/parsing/decorator_compile.rs` | Decorator typecheck/compile phase execution |
| `src/parsing/decorator_pipeline.rs` | `CompiledPipeline` building and optimization |
| `src/parsing/decorator_registry.rs` | Hash-keyed pipeline registry |
| `src/parsing/ownership.rs` | Ownership and move-semantics checks |
| `src/parsing/borrow_check.rs` | Linear borrow state checker |
| `src/parsing/cfg_borrow/` | CFG construction and dataflow borrow checking |
| `src/parsing/lifetime_tracking.rs` | Lifetime contracts and validation |
| `src/parsing/interprocedural.rs` | Cross-function analysis |
| `src/parsing/closure_capture.rs` | Closure capture validation |
| `src/parsing/escape_analysis.rs` | Escape analysis for closures, async, and threads |
| `src/parsing/drop_insertion.rs` | Drop planning |
| `src/parsing/unsafe_pointer_tracking.rs` | Unsafe pointer enforcement |
| `src/parsing/unified_safety_pass.rs` | Eight-phase umbrella pass |
| `src/parsing/compile_time_memory_safety/` | Integrated run-path analyzer |
| `src/parsing/unused_warnings.rs` | Unused entity warnings |
| `src/parsing/variance.rs` | Generic variance computation |
| `src/parsing/safety_hir_adapter.rs` | Place tracking shared abstraction |
| `src/parsing/error.rs` | `LangError` and diagnostics formatting |
| `src/cli/parsing.rs` | Front-end driver ordering all stages |
| `src/memory/raii/mod.rs` | AST-level RAII free injection (called by the driver) |

## Integration points

- The front end feeds `src/semantics/engine.rs`, which re-parses with the recovering parser to build the `SemanticIndex` for IDE features (see [Semantics](systems--semantics)), and `src/typesystem/`, whose checker also gates ALS diagnostics (see [Type system](systems--type-system)).
- Verified HIR is the input to the backend chain; IR structures after HIR are on [Intermediate representations](systems--intermediate-representations), and what the passes prove is the subject of [Memory safety](systems--memory-safety).
- Errors surface through the CLI in `src/main.rs` and as live diagnostics in `als` (`als/src/diagnostics.rs`), both rendering `LangError`.
- Language surface examples of what the parser accepts are in [Language surface](features--language-surface); class and extend syntax in [OOP](features--oop); the command entry points in [Adesh CLI](apps--adesh-cli).

## Entry points for modification

To add a language construct, work through the front end in order: add a `TokenKind` variant and the keyword mapping in `ident()` if it has new syntax (`src/parsing/lexer.rs`, `src/parsing/ast.rs`), parse it in the relevant `src/parsing/parser/` submodule (statements in `statements.rs`, declarations in `declarations.rs` or `type_decls.rs`, expressions in `expressions.rs` or `expressions_primary.rs`), add the `StmtKind` or `ExprKind` variant in `src/parsing/ast.rs`, then lower it in `src/parsing/hir_lower.rs` (`lower_stmt`/`lower_expr` plus `type_from_annotation` if it introduces a type form). Statement-introducing keywords should also be added to the `synchronize()` restart list in `src/parsing/parser/declarations.rs` so the recovering parser resyncs on them.

To add a safety pass, create the file in `src/parsing/`, register it with `pub mod` in `src/parsing/mod.rs`, and write it against `HirModule`. Then choose the wiring that matches its role: a run-path check belongs as a new phase in `CompileTimeMemorySafety::analyze` (`src/parsing/compile_time_memory_safety/mod.rs`) or in `run_safety_passes_with_location` (`src/parsing/hir_passes.rs`); a whole-suite check belongs in `UnifiedSafetyPass::analyze` (`src/parsing/unified_safety_pass.rs`) with a `SafetyError` code. Regression tests driving `check_memory_safety_compile_time` on constructed HIR follow the pattern of `tests/borrow_error_test.rs`.

To add a decorator, parse its definition shape in `src/parsing/parser/functions.rs`, implement any built-in compile-time contract in `execute_typecheck_phase`/`execute_compile_phase` (`src/parsing/decorator_compile.rs`), and, for runtime behavior, handle the `DecoratorPhase::Runtime` body in `src/execution/runtime_core/interpreter_core.rs`.
