# Systems

This section covers the compiler internals in pipeline order: from the front end that turns `.adesh` source into a memory-safe HIR module, through analysis and lowering, down to the backends that execute it, and finally the tooling that ships and tests all of it. Each page names the source files behind the behavior, so you can jump from a description straight into the code.

- [Parsing](systems--parsing): the front end in `src/parsing/`: lexer, recursive-descent parser, AST, HIR lowering, decorator compile phases, and the compile-time memory-safety pass suite, all reported through `LangError` diagnostics.
- [Semantics](systems--semantics): the semantic analysis engine at `src/semantics/engine.rs`, which builds the `SemanticIndex` (symbols, scopes, types) shared by the compiler and the language server.
- [Type system](systems--type-system): type checking and inference in `src/typesystem/`, including fixed-width numeric types, generics, traits, and the layout engine.
- [Intermediate representations](systems--intermediate-representations): the IR chain after HIR: VIR in `src/ir/vir/`, the SSA-form LIR in `src/backends/common/lir/`, and MIR plus the optimization passes that run between them.
- [Memory safety](systems--memory-safety): what the `src/parsing/` safety passes collectively prove, how the unified pass and the integrated analyzer compose, and why a compiled program needs no runtime safety checks.
- [Memory management](systems--memory-management): how memory is actually managed at runtime without a garbage collector: RAII free injection, regions and arenas, ARC `share`/`strong`/`weak`, and the allocators behind them.
- [Execution engine](systems--execution-engine): the 11 backends in `src/backends/` and how each consumes verified HIR or LIR.
- [Toolchain and update](systems--toolchain-and-update): the `adesh` toolchain manager in `src/toolchain/` and the self-updater in `src/update/`, including signed manifests and rollback.
- [Testing infrastructure](systems--testing-infrastructure): the built-in test harness in `src/testing/`, the `tests/` suite layout, and how `@test` functions are discovered and run.
