# Getting started

This page covers the two ways to run AdeshLang: install a prebuilt bundle, or build the workspace from source with Cargo. It also lists the checks to run before you change anything.

## Prerequisites

| Tool | Version | Why you need it |
| ---- | ------- | --------------- |
| Rust | 1.70+ (Edition 2024) | Building the compiler and tools |
| Cargo | included with Rust | Package and build management |
| C compiler / linker | any (GCC, Clang, MSVC, MinGW) | AOT and FFI linking |
| Python | 3.10+ | Only for `ai/` and `mcp/` work |
| Node.js | 18+ | Only for `web_editor/`, `docs-website/`, `als-vscode/` |
| Flutter SDK | stable | Only for `mobile/flutter` |

A Rust toolchain is enough for the core language; the other runtimes only matter if you touch those directories.

## Install a prebuilt bundle

The installers bundle `adesh`, `adl`, `als`, the TUI editor, and the standard library, so no Rust toolchain is required. Packages exist for Windows (setup EXE, MSI, ZIP), Linux (tarball, .deb, .rpm), and macOS (.pkg, .dmg). See [Installers](deployment--installers) for what each package contains.

After installing, verify the setup and pull the native toolchain used by the AOT and GPU backends:

```text
adesh doctor
adesh toolchain install --system
```

The toolchain download is pinned to LLVM/Clang/LLD 23.1.1 plus MLIR tools (`installer/manifests/toolchain-manifest.json`) and is verified against SHA-256 checksums. See [Toolchain and self-update](systems--toolchain-and-update). `--build-mlir-source` also builds the MLIR tools from source (30-90 minutes; rarely needed).

Docker works without any local toolchain:

```bash
docker build -t adeshlang:latest .
docker run --rm -it adeshlang:latest
```

Details are in [Docker](deployment--docker).

## Build from source

```bash
git clone https://github.com/adeshlang/adeshlang.git
cd adeshlang
cargo build            # debug build
cargo build --release  # optimized build (LTO, stripped)
```

The workspace builds five crates: the root `adeshlang` crate (which produces the `adesh` and `adl` binaries), `als`, `editor`, `mobile/bridge`, and `crates/adesh-wasm`. On a first build, expect the release profile to take a while: it uses `lto = "fat"` and one codegen unit (see `Cargo.toml`).

## Run a program

```text
adesh run examples/basics/hello.adesh        # interpreter (default)
adesh run fib.adesh --njit                   # Native JIT backend
adesh repl                                  # interactive prompt
adesh editor                                # TUI editor
adesh build app.adesh --release              # native binary via AOT
```

The backend flags (`--interpreter`, `--bytecode`, `--jit`, `--njit`, `--adaptive-jit`, `--tiered-jit`, `--mixed`, `--safe`, `--aot`, `--wasm`, `--gpu`) all produce the same program behavior; only speed and startup differ. The full flag reference is in [Adesh CLI](apps--adesh-cli) and [Configuration](reference--configuration).

## Run the tests

```bash
cargo test --lib          # compiler unit tests
cargo test --tests        # integration suites in tests/
cargo test --workspace    # everything
```

The integration suites cover borrowing, JIT, the language server, memory safety, regressions, types, and more (`tests/borrow/`, `tests/jit/`, `tests/lsp/`, `tests/memory/`, `tests/regressions/`, `tests/types/`). Examples in `examples/` are executed by `tests/examples_integration.rs`, so a broken example fails CI. Tests written in `.adesh` itself run through `adesh run --test`. See [Testing](how-to-contribute--testing).

## Quick orientation for new developers

1. Read [Architecture](overview--architecture) for the compilation pipeline.
2. Pick an area: front end (`src/parsing/`), semantics (`src/semantics/`), types (`src/typesystem/`), backends (`src/backends/`), stdlib (`src/stdlib/`), or one of the tools (`als/`, `editor/`, `ai/`, `mcp/`).
3. Follow [Development workflow](how-to-contribute--development-workflow) for the branch/test/PR cycle, and check [Patterns and conventions](how-to-contribute--patterns-and-conventions) for how the code is written.
4. The `docs/` directory has deep-dive guides for every subsystem (start at `docs/README.md`); the wiki links the relevant guide on each page.

## Troubleshooting

- **`adesh doctor` reports a missing toolchain**: run `adesh toolchain install --system`. AOT and GPU need it; the interpreter and bytecode VM do not. `adesh repair` fixes common installation problems.
- **Stack overflow in debug builds**: the CLI already spawns the main thread with a 128 MB stack (see `src/main.rs` and `RuntimeConfig::stack_size` in `src/toolchain/config/mod.rs`). If you hit it anyway, there is a `--stack-size` flag.
- **Tests hang on Windows**: some integration tests spawn processes and wait on output; run them with `cargo test --tests -- --test-threads=1` to isolate.
- **Clippy disagreements**: the workspace allows most style lints at the workspace level (see `Cargo.toml` `[workspace.lints]`), so match the surrounding code instead of restyling it. Details are in [Patterns and conventions](how-to-contribute--patterns-and-conventions).
