# ALS language server

The Adesh Language Server (ALS) is the Language Server Protocol (LSP) implementation for AdeshLang (`als/`, crate `als`, binary `als`). It speaks JSON-RPC over stdio and turns the compiler's semantic engine into IDE features: real-time diagnostics, type-aware completion, hover documentation, inlay hints, go-to-definition, find references, rename, document formatting, and semantic token highlighting. It also carries schema-driven editing support for ADL package manifests and lockfiles.

ALS runs the same parsing, semantic, and type-checking code the compiler uses, so editor features agree with what `adesh` itself reports. The five bundled editor integrations (`als-vscode` plus Neovim, Helix, Emacs, and Sublime Text configs) all launch this binary.

## Server structure

`als/src/main.rs` opens a `lsp_server::Connection` over stdio and negotiates server capabilities before entering the message loop. The capabilities advertised in `main.rs` are:

- Full text document sync (`TextDocumentSyncKind::FULL`)
- Completion with trigger characters `.`, `:`, `(`, `@` and a full set of commit characters
- Hover, signature help (triggers `(`, `,`), go-to-definition, find references, document symbols, workspace symbols
- Document formatting, code actions (quick fix and refactor kinds), rename with prepare support
- Semantic tokens (full and range), inlay hints, document links, selection ranges, folding ranges

`als/src/server.rs` holds `AdeshLanguageServer`, the stateful handler. It keeps three pieces of state: a `DocumentStore` (`document.rs`) with open document contents and versions, a `WorkspaceIndex` (`workspace.rs`) that caches a semantic index per open file, and a diagnostics cache keyed by URL. `handle_request` dispatches roughly 24 LSP methods to their provider modules; `handle_notification` handles `didOpen`, `didChange`, `didClose`, and `didSave`, re-indexing the document and pushing fresh diagnostics back to the client after each change.

Position conversion matters here: `document.rs` stores UTF-16-aware `position_to_offset` / `offset_to_position` helpers because LSP columns are UTF-16 code units, while the compiler works in bytes.

## Reusing the adeshlang library

ALS is a thin LSP layer over the compiler crate. Its `Cargo.toml` depends on `adeshlang = { path = ".." }`, and each provider imports the library directly:

- `analysis.rs` imports `adeshlang::parsing::{lexer, parser, ast, error}` to tokenize and parse source and to convert `LangError`s into LSP diagnostics
- `workspace.rs` builds per-file indices with `adeshlang::semantics::index_source_in`, producing `SemanticIndex` values that hold symbols, types, and references
- `hover.rs`, `completion.rs`, and `symbols.rs` query that semantic index (symbol tables, resolved types, type members) instead of text matching
- `diagnostics.rs` runs the compiler type checker with `adeshlang::typesystem::type_system::check_module_in` and reports its errors as diagnostics
- `formatting.rs` delegates to `adeshlang::utils::formatter::format_source`

The module docs in `server.rs` state the design rule directly: all IDE features use the shared semantic engine rather than duplicating compiler logic.

## Feature by feature

### Diagnostics

`diagnostics.rs` combines three sources: parse errors from the recovering parser in `SemanticIndex`, type errors from `check_module_in`, and semantic warnings (`unused variable`, unreachable code). Diagnostics are deduplicated by position and message and pushed to the client on every document change. `server.rs` turns the unused-variable warning into a quick-fix code action that removes the declaration.

### Completion

`completion.rs` is type-aware. Members resolve through the semantic index for expressions like `user.`, the `Math.` namespace is listed from a static table, type position (`let x: `) offers type completions, and expression position mixes visible symbols with builtins. Static tables cover keywords (CFG v2.2, including ownership and memory keywords), built-in functions with signatures and docs (for example `print` options), `Math` members, and other standard library namespaces. `.adl` files route to the ADL provider instead.

### Hover

`hover.rs` renders a signature or type annotation, kind label, parameters, return type, visibility, mutability, async flag, and documentation from the symbol entry. Keywords get built-in hover entries (including ARC keywords `share`, `strong`, `weak`), and type declarations get a richer type-definition hover with fields, methods, and variants. Lookups fall back across the whole workspace index.

### Inlay hints

`inlay_hints.rs` emits `: type` hints for variables and parameters plus ownership hints, using symbol metadata from `analysis.rs`. `semantic_tokens.rs` defines the token legend with custom types for borrowing states (`borrowedVariable`, `ownedVariable`, `movedVariable`, `droppedVariable`, `unsafeFunction`, `region`) and corresponding modifiers, then maps symbols to tokens sorted by position.

### Type narrowing and unused detection

Flow-sensitive type narrowing happens in the compiler's type checker and surfaces through ALS in two ways: hover and inlay hints show the refined types, and diagnostics report typing errors that follow from narrowing (see `docs/type-system-guide.md` and the glossary note that narrowing is implemented in `als/src/analysis.rs` and the type checker). Unused detection is declaration-only liveness: `check_unused_variables_semantic` in `diagnostics.rs` reports `unused variable: \`name\`` when the only occurrence of a symbol is its own declaration.

### ADL manifests

`als/src/adl.rs` (3,191 lines) is ADL (Adesh package manifest) support. It provides schema-driven completion, hover, validation diagnostics, code actions, formatting, semantic tokens, document links, and selection ranges for `.adl` files: `Adesh.adl` project manifests and `adesh.lock.adl` lockfiles. The module docs describe it as the ADL equivalent of the `package.json` editing experience. A `AdlField`/`AdlSection` metadata schema drives field completion with snippets, required-field validation, enum value checking, and version/semver constraints. `server.rs` routes `.adl` URIs to `crate::adl::get_adl_completions`, `get_adl_hover`, and `get_adl_document_symbols` before the semantic path.

## Editor integrations

Five editor integrations ship in the repository:

- `als-vscode/`: the full VS Code extension, packaged as `adesh-vscode-0.3.0.vsix`. `src/extension.ts` (about 21 KB, the only TypeScript file) handles server discovery (`adesh.serverPath`, workspace `target/debug|release` builds, PATH), a status bar indicator, server start/stop/restart/rebuild commands, and the command palette. `syntaxes/` holds TextMate grammars for Adesh and ADL, `snippets/` has `adesh.json` and `adl.json`, `schemas/adl-schema.json` provides ADL validation, and two `language-configuration.json` files cover bracket and folding behavior. Commands include `Adesh: Restart Language Server`, `Adesh: Format Document`, `Adesh: Show Borrow Information`, `Adesh: Run Borrow Checker`, `Adesh: Validate ADL Manifest`, and `Adesh: Add Dependency`.
- `als-neovim/`: `als.lua` plus a README; registers an `als` client for `nvim-lspconfig` with `require('als').setup()`.
- `als-helix/`: `languages.toml` registering the `adesh` language with `language-server = { command = "als" }`, plus a grammar under `als-helix/grammars`.
- `als-emacs/`: `adesh-mode.el`, a major mode wired to `lsp-mode` and `eglot`.
- `als-sublime/`: `LSP.sublime-settings` with an `als` client (`selector: source.adesh`) and an ADL TextMate grammar.

`als/README.md` documents per-editor setup, and `als/ALS_UPDATE_VALIDATION.md` tracks the keyword and syntax surface (ownership, ARC, memory, borrow operators) that ALS and the VS Code extension must keep in sync with the compiler.

## Tests

`tests/lsp/mod.rs` is the LSP integration suite, structured as JSON-based tests covering go-to-definition across imports, workspace symbols, hover output for union, nullable, and visibility cases, signature help, borrow-check diagnostics, and incremental compilation; the current assertions are scaffolding placeholders. `document.rs` and `formatting.rs` carry unit tests for line offset conversion, word lookup, and formatting behavior, and `als/Cargo.toml` brings in `tempfile` as a dev dependency for test workspaces.

## Key abstractions

| Abstraction | Role |
| ----------- | ---- |
| `AdeshLanguageServer` | Stateful LSP handler: documents, workspace index, diagnostics cache, request and notification dispatch |
| `Document` / `DocumentStore` | Open file contents and versions with UTF-16 to byte position conversion |
| `WorkspaceIndex` | Caches a `SemanticIndex` per open file; cross-file declaration, reference, and type lookups |
| `SemanticIndex` (`adeshlang::semantics`) | Compiler-built index of symbols, types, and references that every provider queries |
| `AdlField` / `AdlSection` | Schema metadata driving ADL completion, hover, and validation |

## Key source files

| File | Purpose |
| ---- | ------- |
| `als/src/main.rs` | Entry point: stdio connection, capability negotiation, initialize handshake, message loop |
| `als/src/server.rs` | `AdeshLanguageServer`: LSP request and notification dispatch, re-indexing, diagnostics pushback |
| `als/src/document.rs` | `Document` and `DocumentStore`: content, versions, position conversion |
| `als/src/workspace.rs` | `WorkspaceIndex`: per-file semantic index cache, cross-file resolution, module resolution |
| `als/src/analysis.rs` | Parse via `adeshlang` lexer/parser, token-based symbol lookup, error-to-diagnostic conversion |
| `als/src/completion.rs` | Type-aware completion: keywords, builtins, namespaces, members |
| `als/src/hover.rs` | Hover: signatures, parameters, types, docs, type definitions |
| `als/src/diagnostics.rs` | Diagnostics from parse errors, type checker, unused and unreachable warnings |
| `als/src/symbols.rs` | Definition, references, rename, document symbols |
| `als/src/semantic_tokens.rs` | Semantic token legend (including borrow and ownership tokens) and generation |
| `als/src/inlay_hints.rs` | Type and ownership inlay hints |
| `als/src/formatting.rs` | Document formatting via `adeshlang::utils::formatter` |
| `als/src/adl.rs` | Schema-driven editing for `.adl` manifests and lockfiles |
| `tests/lsp/mod.rs` | LSP integration test suite |
| `als/ALS_UPDATE_VALIDATION.md` | Validation summary for CFG v2.1/v2.2 and ARC keyword support |

## Architecture

```mermaid
flowchart LR
  Ed["Editors<br/>VS Code, Neovim, Helix, Emacs,<br/>Sublime, adesh editor"]
  Ed -->|"JSON-RPC over stdio"| Main["main.rs<br/>stdio connection, capabilities,<br/>message loop"]
  Main --> Server["server.rs<br/>request and notification dispatch"]
  Server --> Docs["document.rs<br/>DocumentStore, full-sync content"]
  Server --> WS["workspace.rs<br/>WorkspaceIndex, per-file SemanticIndex"]
  Server --> Feat["Providers<br/>completion, hover, symbols,<br/>diagnostics, tokens, hints"]
  Server --> Adl["adl.rs<br/>ADL manifest editing"]
  Docs --> Parse["adeshlang::parsing<br/>lexer, parser, AST"]
  WS --> Sem["adeshlang::semantics<br/>SemanticIndex, symbols, types"]
  Feat --> Sem
  Sem --> TC["adeshlang::typesystem<br/>type checker, narrowing"]
  Server --> Fmt["formatting.rs"] --> Form["adeshlang::utils::formatter"]
```

## Integration points

- [Adesh editor](apps--adesh-editor): `editor/src/lsp.rs` spawns the `als` binary and speaks LSP over pipes, feeding diagnostics, completion, hover, and symbol state into the editor UI.
- [Adesh CLI](apps--adesh-cli): the toolchain distributes the `als` binary, and `adesh doctor` (`src/toolchain/cli/doctor.rs`) inspects toolchain and system health; the VS Code extension and editor discover `als` on PATH.
- [Semantics](systems--semantics) and [Type system](systems--type-system): `adeshlang::semantics::index_source_in` builds the `SemanticIndex` ALS queries, and `adeshlang::typesystem::type_system::check_module_in` runs the compiler type checker for diagnostics, including narrowing-driven errors.
- [Package management](features--package-management): `als/src/adl.rs` gives `.adl` manifests and `adesh.lock.adl` lockfiles editing parity with the `adl` CLI.
- [Toolchain and update](systems--toolchain-and-update): ALS ships with the toolchain, and `ALS_UPDATE_VALIDATION.md` tracks the feature parity checklist.

## Entry points for modification

- New LSP method: add the capability in `als/src/main.rs`, a `handle_request` arm plus a handler in `als/src/server.rs`, and the provider logic in the matching module.
- Completion sources: extend the keyword, builtin, and namespace tables in `als/src/completion.rs`.
- New diagnostic category: add a pass in `compute_diagnostics_semantic` in `als/src/diagnostics.rs` and any quick fix in `server.rs`.
- ADL schema: add or adjust `AdlField` entries and sections in `als/src/adl.rs`.
- VS Code behavior: `als-vscode/src/extension.ts` for logic, `als-vscode/package.json` for commands and settings, and `als-vscode/syntaxes/`, `snippets/`, and `schemas/` for grammar and schema data.
- Tests: extend `tests/lsp/mod.rs` or the unit tests in `document.rs` and `formatting.rs`.
