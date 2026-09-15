# Features

This section covers the user-visible capabilities of AdeshLang: what you can write, what the standard library provides, and how a program can be executed. One compiler frontend feeds every execution target, so a feature described here works on whatever backend you select unless the page says otherwise.

- [Execution backends](features--execution-backends) - the eleven ways to run a program, from the default interpreter to Native JIT, AOT binaries, WebAssembly, and a debug-only MLIR GPU path.
- [Standard library](features--standard-library) - the `.adesh` modules (IO, Time, HTTP, TLS, WebSocket, Crypto, Compression, Encoding, Env, Path, Process, Random, System, URL) plus the Rust layers `adesh_core`, `adesh_alloc`, and `adesh_std`.
- [Language surface](features--language-surface) - the syntax and semantics: types, functions, control flow, error handling, and the `share`/`strong`/`weak` ARC reference model.
- [OOP](features--oop) - classes, constructors, properties, abstract classes, interfaces, inheritance, and `@sealed` controls.
- [Async and concurrency](features--async-concurrency) - promises, async functions, and the thread model used by the runtime and standard library.
- [SIMD and parallel](features--simd-parallel) - vectorized operations and parallel execution through `src/backends/common/`.
- [GPU compute](features--gpu-compute) - the MLIR-based GPU backend for CUDA, ROCm, Vulkan, and Metal, available in debug builds.
- [FFI](features--ffi) - calling C libraries through `@cImport`, header parsing, and import/export bindings.
- [Package management](features--package-management) - the `adl` package manager, projects, dependencies, and lockfiles under `src/ecosystem/`.
- [AI assistant](features--ai-assistant) - the bundled AdeshLang-specific model and the `adesh ai` workflow.
- [MCP integration](features--mcp-integration) - the `mcp/` server that exposes the `adesh` and `adl` toolchain to AI assistants.

For how these features are implemented internally, see [Systems](systems) and the [Adesh CLI](apps--adesh-cli) page for running them.
