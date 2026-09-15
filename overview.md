# AdeshLang overview

AdeshLang is a statically-typed, multi-backend programming language written in Rust. It delivers Rust-style compile-time memory safety (ownership, borrowing, lifetimes) without a garbage collector, and it runs the same program on eleven execution backends, from a plain interpreter to Native JIT, AOT binaries, WebAssembly, and MLIR-based GPU execution. This repository holds the entire language stack: compiler, runtime, standard library, package manager, language server, TUI editor, an AI coding model, installers, and documentation.

This page gives you the lay of the land. For how the pieces fit together, see [Architecture](overview--architecture). To build and run the language yourself, see [Getting started](overview--getting-started).

## What the project ships

| Piece | Binary / location | What it does |
| ----- | ----------------- | ------------- |
| Compiler & runtime | `adesh` (`src/main.rs`) | Run, compile, and inspect `.adesh` programs across all backends |
| Package manager | `adl` (`src/bin/adl.rs`) | Projects, dependencies, lockfiles (`src/ecosystem/`) |
| Language server | `als` (`als/`) | LSP server: diagnostics, completion, hover, inlay hints |
| TUI editor | `adesh editor` (`editor/`) | Terminal IDE with highlighting, buffers, and a backend runner |
| Web editor | `web_editor/` | In-browser editor running the interpreter via WASM |
| Mobile runtime | `mobile/` | Flutter app plus a Rust bridge for Android/iOS |
| AI model | `ai/` | A small specialized LLM for AdeshLang code, wired into `adesh ai` |
| MCP server | `mcp/` | Exposes the `adesh`/`adl` toolchain to AI assistants |
| Installers | `installer/`, `Dockerfile` | Windows, Linux, macOS packages and Docker images |
| Docs site | `docs-website/` | Docusaurus site published to Vercel |

## Why the language looks the way it does

Three decisions shape most of the code:

1. **Memory safety is a compile-time property.** Before any backend runs, the compiler performs ownership, borrow, lifetime, escape, and drop analysis (see [Memory safety](systems--memory-safety)). There is no GC and no runtime safety tax, which is why the runtime can offer first-class ARC with `share`, `strong`, and `weak` references instead.
2. **One language, many execution targets.** The compiler lowers source through HIR and VIR to an SSA-style LIR that feeds every backend (see [Intermediate representations](systems--intermediate-representations) and [Execution backends](features--execution-backends)). The backends promise semantic parity: a program produces the same result whether interpreted or JIT-compiled.
3. **The toolchain is bundled, not assumed.** A pinned LLVM/Clang/LLD 23.1.1 toolchain (plus MLIR for the GPU backend) is downloaded and SHA-256 verified by `adesh toolchain` (see [Toolchain and self-update](systems--toolchain-and-update)), so AOT and GPU targets do not depend on whatever compiler happens to be on the machine.

## Repository layout

```text
src/            Compiler core: parsing, semantics, typesystem, IR, backends,
                memory, runtime, stdlib, CLI, ecosystem (adl), toolchain, update
als/            Language server (LSP)
als-vscode/     VS Code extension (plus als-neovim, als-helix, als-emacs, als-sublime)
editor/         TUI editor (ratatui)
ai/             AI model: dataset, training, evaluation, inference (Python)
mcp/            MCP server for AI assistants (Python)
web_editor/     Browser editor (React + Monaco)
mobile/         Flutter app and Rust bridge
crates/         adesh-wasm: wasm32 binding of the interpreter
installer/      Windows / Linux / macOS installer sources
docs/           40+ user and developer guides
docs-website/   Docusaurus documentation site
examples/       ~75 topic directories of runnable .adesh examples
tests/          53 integration test files plus feature-area suites
benches/        Criterion benchmarks
```

## Documentation map

The wiki mirrors the code's shape:

- [Architecture](overview--architecture) - the compilation pipeline and how the tools connect
- [Getting started](overview--getting-started) - build, test, and run instructions
- [Glossary](overview--glossary) - the project's vocabulary (HIR, VIR, ADL, ALS, ARC, ATP...)
- [Apps](apps) - the binaries you can run
- [Systems](systems) - compiler internals
- [Features](features) - user-visible language capabilities
- [By the numbers](by-the-numbers) - a quantitative snapshot of the codebase
- [How to contribute](how-to-contribute) - working in this repository
