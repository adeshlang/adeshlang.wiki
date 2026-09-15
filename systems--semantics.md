# Semantics

The semantics module gives AdeshLang a queryable model of a source file: it resolves names to declarations, builds symbol tables and lexical scopes, and infers expression types well enough to answer IDE questions like "what members does `User` have" and "where is `save` declared". It exists in two halves: `src/semantics/engine.rs`, a single-file semantic index that powers the language server, the `adesh check` command, and the mobile bridge; and `src/semantics/mod.rs`, a facade that re-exports the compiler's semantic validation passes (ownership, borrow checking, decorators) from `src/parsing/` under one namespace.

## What the module actually does

The name `semantics` covers two different jobs, and it is worth keeping them apart.

The first job is semantic indexing for tooling. `src/semantics/engine.rs` (about 3,000 lines) parses a source file and returns a `SemanticIndex`: every type definition, every symbol with its source span, the scope tree, function signatures, aliases, imports, and parse errors, all in one struct that IDE features can query. Its module doc describes it as "reusable semantic analysis infrastructure that sits on top of the compiler's existing parser, AST, and type system", shared between the compiler and the Adesh Language Server.

The second job is semantic validation between parsing and codegen, and that job does not live in this directory. The compiler's real validation of ownership, borrows, lifetimes, drops, and decorators runs on HIR from `src/parsing/` (`ownership.rs`, `borrow_check.rs`, `unified_safety_pass.rs`, the decorator pipeline, and friends). `src/semantics/mod.rs` makes those passes reachable as `crate::semantics::*` by re-exporting them, but the engine never invokes them. The passes themselves are documented on [Parsing](systems--parsing) and [Memory safety](systems--memory-safety); this page covers the indexing engine.

## The semantic index

`index_source` and `index_source_in` (at `src/semantics/engine.rs:1489`) are the entry points. They run the compiler's `Lexer` and then the parser's recovering mode (`parse_program_recovering`), which returns partial ASTs for broken or incomplete source, exactly what an editor needs when the user is mid-edit. From the statements and tokens they build a `SemanticIndex` holding:

- `types`: a `FastMap<String, TypeDefinition>` of classes, structs, enums, interfaces, and type aliases, each with fields, methods, static methods, static properties, and the parent type for inheritance.
- `symbols`: a flat `Vec<SymbolEntry>`, one per declaration, carrying name, `SemanticSymbolKind` (variable, constant, parameter, function, method, static method, field, property, class, struct, enum, enum variant, interface, type alias, module, import), resolved `Ty` when known, the source type annotation, 1-based line/column span, `VisibilityKind`, mutability, documentation comment, signature, parameter list, return type, generic type parameters, async flag, parent type, and export flag.
- `scopes`: a tree of `ScopeInfo` nodes (`ScopeKind` distinguishes module, function, and block scopes) built by `build_scope_tree`, each listing the symbols declared inside it.
- `fns`, `fns_type_params`, `fns_ret_types`: function signature tables, collected by reusing the compiler's `collect_sigs` from `src/typesystem/type_system/entry.rs`.
- `aliases` and `generic_aliases`: simple aliases resolved to `Ty` values, plus generic alias declarations kept as AST for instantiation.
- `imports` and `exports`: `ImportInfo` records (module, default, named kinds) and the exported-name set.
- `errors`: `LangError` values from lexing and parsing, with file/line/column context.

The collect side is a set of free functions in the same file: `collect_symbols`, `collect_function_symbols`, `collect_class_symbols`, `collect_symbols_from_expr`, `collect_imports`, `collect_exports`, `collect_type_aliases`, `collect_struct_types`, `collect_type_definition`, and `collect_custom_types_names`.

## Queries the engine answers

`SemanticIndex` exposes the query methods that every ALS feature calls:

- `find_symbol_at(line, col)` and `find_declaration(name)` map positions and names to `SymbolEntry` records, using the retained token stream (`token_at`, `identifier_at`, `identifier_or_keyword_at`) for position mapping.
- `find_references_by_name(name)` returns every occurrence span for find-all-references.
- `resolve_type(type_str)` and `resolve_symbol_type(name)` produce `Ty` values for hover and signature help, falling back to `find_variable_initializer` to infer from initializers when no annotation exists.
- `infer_type(expr)` runs the enhanced inference described below.
- `get_type(name)` and `get_type_members(ty_name)` return a type's definition and its full member list, walking parent links for inherited members with a visited set to break cycles.
- `completions_for_type(ty)`, `visible_symbols_at(line, col)`, and `type_completions` produce `CompletionCandidate` lists, including hand-maintained completion tables for builtin array methods (`push`, `pop`, `map`, `filter`, `reduce`, `slice`, `sort`, and so on) and builtin string methods (`toUpperCase`, `split`, `startsWith`, `charAt`, and so on) in `builtin_array_completions` and `builtin_string_completions`.

The module doc calls out the engine's main improvement over the raw compiler type checker: member resolution. The base `infer_expr_type` in `src/typesystem/type_system/expression_inference.rs` returns `Ty::Any` for a member access like `user.name`. The engine's `infer_type_internal`, `resolve_member_type`, `resolve_member_type_by_name`, and `find_member` resolve the receiver's type first, then look up the member in that type's `TypeDefinition`, so `user.name` gets the real field type and `user.save()` gets the real return type. Generic receivers are handled by walking the function's type-parameter map.

## How a file flows through the engine

```mermaid
flowchart TD
    SRC[Source text] --> LEX[Lexer<br/>src/parsing/lexer.rs]
    LEX --> PAR[Recovering parser<br/>parse_program_recovering]
    PAR --> IDX[index_source_in<br/>src/semantics/engine.rs]
    IDX --> T[Type index<br/>classes, structs, enums, interfaces]
    IDX --> S[Symbol table<br/>all symbols with spans]
    IDX --> SC[Scope tree<br/>module, function, block]
    IDX --> F[Function signature tables]
    IDX --> IM[Imports and exports]
    T --> Q[SemanticIndex queries]
    S --> Q
    SC --> Q
    F --> Q
    IM --> Q
    Q --> C[Completion<br/>als/src/completion.rs]
    Q --> H[Hover<br/>als/src/hover.rs]
    Q --> D[Diagnostics<br/>als/src/diagnostics.rs]
    Q --> G[Document symbols<br/>als/src/symbols.rs]
    Q --> W[Workspace index<br/>als/src/workspace.rs]
```

## Internal organization of engine.rs

Because the engine is one large file, its layout is worth mapping before modifying it. Reading top to bottom:

1. Data model (roughly lines 1-300): `SemanticSymbolKind`, `VisibilityKind`, `SymbolEntry`, `TypeMember`, `TypeDefinition`, `ImportInfo`, `ImportKind`, `ScopeInfo`, `ScopeKind`, `ResolvedSymbol`, `CompletionCandidate`, `SemanticIndex`.
2. Index construction (roughly lines 1489-2830): `index_source`, `index_source_in`, and the `collect_*` and `build_scope_tree` functions they drive.
3. Query methods on `impl SemanticIndex` (roughly lines 300-1290, one contiguous impl block): lookups, position mapping, references, member collection, and type resolution.
4. Enhanced inference inside that impl block (roughly lines 550-910): `infer_type`, `infer_type_internal`, `resolve_member_type`, `resolve_member_type_by_name`, `find_member`.
5. Completion engine, also inside the impl block (roughly lines 900-1290): `completions_for_type`, `visible_symbols_at`, `type_completions`, and the builtin completion tables.
6. Helpers (roughly lines 1280-1490): `nominal_type`, `base_type_name`, `find_let_init`, `is_keyword_token`, `simple_completion`, `map_visibility`, `map_visibility_kind`.
7. Unit tests (roughly lines 2830-3071): inline `#[cfg(test)]` module covering indexing, member resolution, enum variants, completions, and inference from annotations and constructors.

## How it interacts with the rest of the compiler

The engine is a consumer of the front end, not a pipeline stage. It reuses `Lexer`, `Parser`, the AST types from `src/parsing/ast.rs`, `LangError` from `src/parsing/error.rs`, and four entry points from the type system: `collect_sigs`, `infer_expr_type`, `resolve_type_name`, and `type_from_name`. Nothing in the compile path depends on it; `adesh run` reaches validation through the HIR safety passes instead. The relationship with the type checker is complementary rather than sequential: `check_module_in` decides whether a program type-checks, while the engine explains a program to tools, and adds the member resolution that the checker deliberately leaves as `Ty::Any`.

## Integration points

- ALS keeps one `SemanticIndex` per open file in `WorkspaceIndex` (`als/src/workspace.rs`), with cross-file type lookup via `find_type_index`, and refreshes it on change. `als/src/server.rs` routes requests through `get_or_index`.
- `als/src/completion.rs`, `als/src/hover.rs`, and `als/src/symbols.rs` call the index's completion candidates, hover details, and symbol kinds for LSP responses.
- `als/src/diagnostics.rs` combines three sources in `compute_diagnostics_semantic`: parse errors from the index, type errors from `check_module_in`, and semantic warnings (unused variables, unreachable code) computed from the index. The older token-level helpers in `als/src/analysis.rs` (`analyze`, `find_symbol_position`) remain as the legacy path that predates the engine.
- The `adesh check` command indexes the file through `semantics::index_source_in` in `src/main.rs` before type checking and safety validation.
- The mobile bridge uses the same entry point to produce diagnostics for editor embeds (`mobile/bridge/src/session.rs`).
- `tests/test_memory_diagnostics.rs` exercises the engine as part of the diagnostics regression suite.

## Key source files

| File | Purpose |
| --- | --- |
| `src/semantics/engine.rs` | The semantic engine: `SemanticIndex` data model, `index_source`/`index_source_in`, query methods, member resolution, completion tables |
| `src/semantics/mod.rs` | Facade: exports the engine's types plus re-exports of the `src/parsing/` safety and decorator passes under `crate::semantics` |
| `src/parsing/ast.rs` | AST and token kinds the engine indexes |
| `src/parsing/parser.rs` | `parse_program_recovering`, the partial-parse mode that makes IDE indexing work on broken source |
| `src/typesystem/type_system/entry.rs` | `collect_sigs`, reused for the index's function signature tables |
| `src/typesystem/type_system/expression_inference.rs` | `infer_expr_type`, the base inference the engine extends with member resolution |
| `src/typesystem/checker/mod.rs` | `Ty`, the type vocabulary the index stores on symbols |
| `als/src/workspace.rs` | Per-file index cache and cross-file type lookup for the language server |
| `als/src/diagnostics.rs` | Merges index parse errors, type-checker errors, and semantic warnings into LSP diagnostics |

## Entry points for modification

- To index a new declaration form, add collection logic to `collect_symbols`, `collect_class_symbols`, or `collect_function_symbols` in `src/semantics/engine.rs`, then extend `SemanticSymbolKind` if the form needs its own kind, and export the new kind from `src/semantics/mod.rs`.
- To improve a single IDE feature, start from the query methods on `impl SemanticIndex` (lookups and position mapping near the top of the file, completions near the end); the ALS side that consumes them is named per feature under `als/src/`.
- To teach inference a new expression form, extend `infer_type_internal` and, when the form involves fields or methods, `resolve_member_type` and `find_member`. Mirror any change in `src/typesystem/type_system/expression_inference.rs` only if the compiler's checker should know it too.
- To add builtin completions, extend `builtin_array_completions` or `builtin_string_completions`.
- To add a semantic warning (the `als/src/diagnostics.rs` kind, not a hard error), follow `check_unused_variables_semantic` and `check_unreachable_code_semantic`: read symbols from the index and return LSP `Diagnostic` values.
- Do not add safety validation here; the ownership, borrow, and decorator passes stay in `src/parsing/` and are only re-exported through this module. New validation belongs in the unified safety pass, per [Memory safety](systems--memory-safety).
