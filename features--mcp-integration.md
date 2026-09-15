# MCP integration

The `mcp/` directory contains a Model Context Protocol server, the `adesh_mcp` Python package, that exposes the entire AdeshLang toolchain to AI assistants such as Claude, Cursor, and Windsurf. Instead of guessing CLI flags, an assistant calls versioned tools that run the real `adesh` and `adl` binaries in subprocesses and read the language documentation as MCP resources. The server holds no state of its own: every tool call bottoms out in the same binaries a developer would run by hand.

## How the server is built

`mcp/adesh_mcp/server.py` builds a FastMCP instance named "AdeshLang MCP" (version 0.3.0) and wires three registries into it: `register_tools`, `register_resources`, and `register_prompts`. The package metadata in `mcp/pyproject.toml` requires Python 3.10+ with `mcp` and `fastmcp`, and installs a console script, `adesh-mcp`, that calls `adesh_mcp.server:main`.

```mermaid
flowchart LR
    user["Developer"] --> assistant["AI assistant<br/>Claude, Cursor, Windsurf"]
    assistant -->|"MCP"| server["adesh-mcp<br/>mcp/adesh_mcp/server.py"]
    server --> tools["59 tools<br/>mcp/adesh_mcp/tools.py"]
    server --> res["4 resources<br/>mcp/adesh_mcp/resources.py"]
    server --> pr["3 prompts<br/>mcp/adesh_mcp/prompts.py"]
    tools --> runner["run_cli_command<br/>mcp/adesh_mcp/cli_runner.py"]
    runner --> adesh["adesh binary"]
    runner --> adl["adl binary"]
    adesh --> program[".adesh program or ADL project"]
    adl --> program
```

`mcp/adesh_mcp/cli_runner.py` is the bridge to the real toolchain. `find_binary` probes `target/release`, `target/debug`, and the system `PATH`, and falls back to `cargo run --quiet --bin <name>` so the server works straight from a fresh checkout. `run_cli_command` executes the binary as a subprocess with a 60 second default timeout and returns a uniform `{success, exit_code, stdout, stderr}` dictionary, which is what every tool hands back to the assistant.

## Tool catalog

`mcp/adesh_mcp/tools.py` registers 59 tools: 15 for the `adesh` language CLI, 42 for the `adl` package manager, and 2 file helpers. The README highlights a subset; the tool file is the authoritative list.

### adesh language tools

| Tool | Wraps | Notes |
| ---- | ----- | ----- |
| `adesh_run` | `adesh run` | `backend` maps to `--interpreter`, `--jit`, `--njit`, `--vm`, `--adaptive`, `--tiered`, `--mixed`, `--safe`, `--gpu`, and more; `opt_level` from O0 to O3; flags for profiling, memory stats, type checking, strict types, fast recursion, TCO, memoization, GC mode, embedded mode, and program arguments. `safe=True` is rejected on non-interpreter backends. |
| `adesh_build` | `adesh build` | Native binaries, static/shared libraries, and object files, including embedded builds. |
| `adesh_check` | `adesh check` | Static type and ownership/borrow analysis without code generation; `--strict-types` and `--show-inferred`. |
| `adesh_format` | `adesh format` | Format or verify formatting with `--write`, `--check`, custom indent width, and tabs. |
| `adesh_compile_aot` | `adesh compile-aot` | AOT compilation with explicit control: shared/static/object output, `--emit-header` for C FFI headers, opt level, debug info, `-fPIC`, and cross-compilation targets. |
| `adesh_compile_wasm` | `adesh compile-wasm` | Compile to WebAssembly bytecode. |
| `adesh_compile_wasm_js` | `adesh compile-wasm-js` | Compile to WebAssembly plus a JavaScript browser loader package. |
| `adesh_dump_ir` | `adesh run --dump-<stage>` | Dumps intermediate representations: AST, HIR, VIR, LIR, MLIR, or CFG, with optional write-to-file. |
| `adesh_disassemble` | `adesh disassemble` | Disassembles a compiled `.adeshbc` bytecode file into readable instructions. |
| `adesh_docs` | `adesh docs` | Generates HTML API documentation for a source file. |
| `adesh_doctor` | `adesh doctor` | Diagnoses toolchain health, LLVM compilers, linkers, and `PATH`. |
| `adesh_env` | `adesh env` | Reports environment paths, active toolchain directories, and target triples. |
| `adesh_repair` | `adesh repair` | Self-repairs toolchain caches and package directories. |
| `adesh_target` | `adesh target` | Lists or inspects cross-compilation target triples. |
| `adesh_gpu_check` | `adesh gpu-check` | Probes GPU devices and MLIR dialect toolchains (CUDA, ROCm, Vulkan, Metal), with `-v` and `--json` modes. |

### adl package manager tools

Each `adl_*` tool mirrors the `adl` subcommand of the same name, grouped here by purpose:

- **Project lifecycle:** `adl_new` (templates: app, lib, workspace, plugin, package), `adl_init`, `adl_build`, `adl_run`, `adl_test`, `adl_check`, `adl_clean`
- **Dependencies and lockfiles:** `adl_add`, `adl_remove`, `adl_install`, `adl_restore`, `adl_update`, `adl_upgrade`, `adl_resolve`, `adl_search`, `adl_vendor`
- **Inspection:** `adl_info`, `adl_list`, `adl_tree`, `adl_graph`, `adl_why`, `adl_doc`
- **Code quality:** `adl_fmt`, `adl_lint`, `adl_benchmark`, `adl_profile`
- **Registry and publishing:** `adl_login`, `adl_logout`, `adl_publish`, `adl_unpublish`, `adl_package`, `adl_verify`
- **Environment and diagnostics:** `adl_doctor`, `adl_env`, `adl_config`, `adl_target`, `adl_backend`, `adl_cache`, `adl_workspace`, `adl_script`, `adl_version`, `adl_generate`

### File helpers

`create_file` and `read_file` let an assistant write and read source files without shell access. Both reject paths that escape the server's working directory via a common-path check, so the assistant cannot touch files outside the project it was started in.

## Resources

Resources are served from `adesh://` URIs and stream real documentation out of `docs/`, so the assistant reads the same pages a developer would:

| URI | Source | Content |
| --- | ----- | ------- |
| `adesh://docs/language-reference` | `docs/language-reference.md` | Types, control flow, functions, OOP, memory safety, concurrency |
| `adesh://docs/cli-reference` | `docs/cli-guide.md` | All `adesh` commands, backend flags, and IR dumping flags |
| `adesh://docs/stdlib` | `docs/stdlib-guide.md` | Built-in modules: Crypto, TLS, HTTP, WebSocket, IO, Path, Env, Compression, Encoding, Time, Random, Math |
| `adesh://templates/manifest` | inline in `mcp/adesh_mcp/resources.py` | Boilerplate `adesh.adl` manifest template |

## Prompts

Three reusable prompts encode workflows that chain several tools together:

| Prompt | Purpose |
| ------ | ------- |
| `create_adesh_project` | Scaffolds a project with `adl_new`, inspects the layout, writes an entry point, and verifies with `adl_run` |
| `debug_adesh_code` | Runs `adesh_check`, inspects IR with `adesh_dump_ir` (AST or HIR stage), fixes the errors, and verifies with `adesh_run` |
| `optimize_performance` | Benchmarks a file across `interpreter`, `jit`, and `njit` backends with profiling and memory stats, then recommends a backend and flags such as `-O3` |

## Running the server

```bash
# Dependencies
pip install mcp fastmcp

# Method 1: install the package, then run the console script
pip install -e mcp/
adesh-mcp

# Method 2: run directly as a module
python3 -m adesh_mcp
```

For Claude Desktop or any other MCP client, add the server to the client configuration (from `mcp/README.md`):

```json
{
  "mcpServers": {
    "adeshlang": {
      "command": "adesh-mcp",
      "cwd": "/path/to/mylang"
    }
  }
}
```

The `cwd` matters for the file helpers: `create_file` and `read_file` refuse paths outside the server's working directory. `find_binary` instead derives the repository root from the package's own location, so `target/release` builds are found regardless of where the server was started.

There is a second, separate MCP server inside the AI project: `adesh ai mcp` starts `ai/src/mcp/server.py`, which exposes the AI model itself (`adesh_generate`, `adesh_explain`, `adesh_fix`) rather than the CLI toolchain. See [AI assistant](features--ai-assistant) for that side.

## Key source files

| File | Purpose |
| ---- | ------- |
| `mcp/adesh_mcp/server.py` | FastMCP instance, registration of tools/resources/prompts, `main()` entry point |
| `mcp/adesh_mcp/tools.py` | All 59 tool implementations over `adesh` and `adl` |
| `mcp/adesh_mcp/resources.py` | The four documentation and template resources |
| `mcp/adesh_mcp/prompts.py` | The three workflow prompts |
| `mcp/adesh_mcp/cli_runner.py` | Binary discovery and subprocess execution with timeout |
| `mcp/adesh_mcp/__main__.py` | Enables `python -m adesh_mcp` |
| `mcp/pyproject.toml` | Package metadata, dependencies, and the `adesh-mcp` console script |
| `mcp/README.md` | Capability overview and client configuration example |

## Entry points for modification

- **Adding a tool.** Add a function decorated with `@mcp_server.tool(name=..., description=...)` inside `register_tools` in `mcp/adesh_mcp/tools.py`, and implement it with `run_cli_command` from `mcp/adesh_mcp/cli_runner.py`. Type-annotated parameters become the tool's input schema automatically; nothing else needs registration because `create_server` calls `register_tools` on startup.
- **Adding a resource.** Add a `@mcp_server.resource` function in `mcp/adesh_mcp/resources.py` with a `adesh://` URI and a mime type; it can read any file under `docs/`.
- **Adding a prompt.** Add a `@mcp_server.prompt` function in `mcp/adesh_mcp/prompts.py`. Keep prompts tool-chaining oriented: they work best when each step names a concrete tool to call.
- **Adjusting binary resolution or timeouts.** Both live in `mcp/adesh_mcp/cli_runner.py`; every tool inherits them, so a change there applies server-wide.

The `mcp/` tree ships no test suite of its own; changes are exercised through the binaries the tools wrap. See [Testing](how-to-contribute--testing) for how the repository's test suites run.

## Further reading

- [AI assistant](features--ai-assistant) for the model the tools help build and use
- [Adesh CLI](apps--adesh-cli) for the full command surface the tools wrap
- [Package management](features--package-management) for what the `adl_*` tools operate on
- [GPU compute](features--gpu-compute) for the backends `adesh_gpu_check` probes
- [Execution backends](features--execution-backends) for the `backend` parameter of `adesh_run`
