# Architecture

AdeshLang is one Cargo workspace with five members: the root `adeshlang` crate (compiler, runtime, standard library, and the `adesh`/`adl` binaries), the `als` language server, the `editor` TUI application, the `mobile/bridge` crate, and `crates/adesh-wasm` (the interpreter bound to `wasm32-unknown-unknown`). Everything a user installs comes out of this tree.

## The compilation pipeline

Source code moves through a fixed sequence of representations. Each stage has a clear job, and the stages are where you should look when something goes wrong.

```mermaid
graph LR
    SRC[".adesh source"] --> LEX["Lexer<br/>src/parsing/lexer.rs"]
    LEX --> AST["AST<br/>src/parsing/ast.rs"]
    AST --> HIR["HIR + safety passes<br/>src/parsing/hir_lower.rs"]
    HIR --> SEM["Semantic analysis<br/>src/semantics/engine.rs"]
    SEM --> TYPES["Type checking<br/>src/typesystem/"]
    TYPES --> VIR["VIR<br/>src/ir/vir/"]
    VIR --> LIR["LIR (SSA)<br/>src/backends/common/lir/"]
    LIR --> BE["Execution backends<br/>src/backends/"]
```

Key points about the pipeline:

- **Parsing produces more than a tree.** The `src/parsing/` directory lowers the AST into HIR and runs the safety machinery that defines the language: borrow checking (`src/parsing/borrow_check.rs`), ownership analysis (`src/parsing/ownership.rs`), escape analysis (`src/parsing/escape_analysis.rs`), lifetime tracking (`src/parsing/lifetime_tracking.rs`), drop insertion (`src/parsing/drop_insertion.rs`), interprocedural analysis (`src/parsing/interprocedural.rs`), an integrated compile-time memory safety gate (`src/parsing/compile_time_memory_safety/`), and an umbrella pass that bundles all phases (`src/parsing/unified_safety_pass.rs`).
- **VIR is the normal backend entry point.** Backends consume VIR (`src/ir/vir/`); LIR (`src/backends/common/lir/`) is the typed, SSA-style layer used by the JIT and AOT families. The `use_lir` config flag selects the older LIR path. A direct VIR lowering exists in `src/backends/lowering/` to bypass LIR.
- **Safety validation runs before execution on every backend.** The interpreter, the bytecode VM, and the JITs all receive code that has already passed ownership and borrow checks (the driver is `check_ownership_and_parse_in` in `src/cli/parsing.rs`). That is the "compile-time memory safety, zero GC" claim expressed in code.

## The eleven execution backends

The backend enum in `src/toolchain/config/mod.rs` is the authoritative list: Interpreter (the default), JIT, NativeJit (Cranelift code generation), Mixed, Safe, Bytecode, AdaptiveJit, TieredJit, Aot, Wasm, and Gpu (debug builds only). They are documented from the user's point of view in [Execution backends](features--execution-backends) and from the inside in [Execution engine](systems--execution-engine).

```mermaid
graph TD
    subgraph Frontend
        P["src/parsing/"] 
        S["src/semantics/"]
        T["src/typesystem/"]
    end
    subgraph IR
        IRDIR["src/ir/ (HIR, MIR, VIR)"]
        LIR["src/backends/common/lir"]
    end
    subgraph Backends
        INT["interpreter_backend"]
        VM["execution/bytecode + vm"]
        JIT["jit/ (native, adaptive, tiered)"]
        AOT["aot/ (Cranelift + linker)"]
        WASM["wasm_backend/ + wasm/"]
        MLIR["mlir/ (GPU)"]
    end
    Frontend --> IRDIR --> LIR
    IRDIR --> INT
    IRDIR --> VM
    LIR --> JIT
    LIR --> AOT
    LIR --> WASM
    IRDIR --> MLIR
```

## Runtime and memory

Execution lives in `src/execution/runtime_core/` (re-exported as `runtime`): the tree-walking interpreter core, the bytecode compiler in `src/execution/bytecode/`, the VM in `src/execution/vm/`, and the ARC runtime bridge in `src/execution/runtime_core/interpreter/arc_bridge.rs` (re-exported from `src/lib.rs` so AOT-compiled binaries can link against it). Runtime memory management, including the dynamic allocator, RAII policies, cycle handling, and the ARC implementation, lives in `src/memory/` and is covered in [Memory management](systems--memory-management).

The standard library has two halves. Rust-native layers (`src/stdlib/adesh_core`, `src/stdlib/adesh_alloc`, `src/stdlib/adesh_std`) provide zero-GC containers and OS integration. `.adesh`-authored modules (`src/stdlib/*.adesh`, `src/runtime/stdlib_src/`) provide IO, HTTP, TLS, WebSocket, Crypto, Compression, Encoding, Env, Path, Process, Random, System, Time, and URL. See [Standard library](features--standard-library).

## Tools around the compiler

```mermaid
graph LR
    subgraph Developer tools
        CLI["adesh CLI<br/>src/main.rs"]
        ADL["adl pkg manager<br/>src/ecosystem/"]
        ALS["als language server<br/>als/src/server.rs"]
        ED["TUI editor<br/>editor/src/app.rs"]
    end
    subgraph AI
        AIM["ai/ (training + inference)"]
        MCP["mcp/ (MCP server)"]
    end
    CLI --> CORE["adeshlang lib crate<br/>src/lib.rs"]
    ADL --> CORE
    ALS --> CORE
    ED --> ALS
    CLI --> AIM
    MCP --> CLI
    MCP --> ADL
```

- The `adesh` CLI (`src/main.rs`) is the front door for everything: `run`, `repl`, `build`, `compile`, `disassemble`, `docs`, `fmt`, `check`, `init`, `doctor`, `env`, `crypto`, `editor`, `ai`, `toolchain`, `update`. See [Adesh CLI](apps--adesh-cli).
- The `adl` package manager reads `adesh.adl` manifests, resolves dependencies, and writes lockfiles with SHA-256 integrity. See [Package management](features--package-management).
- The `als` language server and the TUI editor are separate binaries in the workspace (`als/`, `editor/`), documented in [ALS language server](apps--als) and [Adesh editor](apps--adesh-editor).
- The AI stack is a Python pipeline (`ai/`) that trains a small model on compiler-verified AdeshLang code, and a Python MCP server (`mcp/`) that lets assistants drive the toolchain. See [AI assistant](features--ai-assistant) and [MCP integration](features--mcp-integration).
- The web editor (`web_editor/` plus `crates/adesh-wasm`) compiles the interpreter to WebAssembly and runs user programs in a Web Worker, with a TypeScript interpreter as fallback. See [Web editor](apps--web-editor) and [Mobile](apps--mobile).

## Language breakdown

Rust dominates the codebase (~730 `.rs` files across `src/`, `als/`, `editor/`, and `crates/`), but the repository is deliberately polyglot: ~960 `.adesh` examples and stdlib modules, Python for the AI model and MCP server, TypeScript/React for the web editor and docs site, and Dart for the mobile app. Exact counts and trends are in [By the numbers](by-the-numbers).

## Build and delivery

CI (`.github/workflows/ci.yml`) runs `cargo fmt --check`, clippy with warnings denied, `cargo test --lib` plus integration tests on Ubuntu, and a Windows build. Release engineering (`installer/`, `.github/workflows/release.yml`, `Dockerfile`, `Dockerfile.slim`) produces installers for Windows (setup EXE/MSI/ZIP), Linux (tarball/deb/rpm), macOS (pkg/dmg), and Docker images; the docs site deploys to Vercel. The native toolchain (pinned LLVM/Clang/LLD 23.1.1 plus MLIR, per `installer/manifests/toolchain-manifest.json`) is downloaded and SHA-256 verified at install time rather than bundled. See [Deployment](deployment).

## Where to go next

- Compiler internals start at [Parsing](systems--parsing) and run through [Semantics](systems--semantics), [Type system](systems--type-system), and the [Intermediate representations](systems--intermediate-representations).
- Language surface features (OOP, async, SIMD, FFI) are under [Features](features).
- Security properties and reporting are on the [Security](security) page.
