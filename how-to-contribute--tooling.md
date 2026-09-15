# Tooling

This page covers the build system and developer tooling around the compiler: the Cargo workspace, build profiles, feature flags, lint setup, code generators, CI, and docs tooling. The LLVM/MLIR native toolchain that AOT and GPU builds need is covered separately in [Toolchain and self-update](systems--toolchain-and-update).

## Workspace layout

`Cargo.toml` at the repository root defines a five-member workspace with `resolver = "2"`:

| Member | Contents |
| ------ | -------- |
| `.` (`adeshlang`) | Compiler, runtime, standard library, and the CLI binaries `adesh` (`src/main.rs`) and `adl` (`src/bin/adl.rs`); the library at `src/lib.rs` builds as staticlib/cdylib/rlib |
| `als` | The Adesh Language Server |
| `editor` | The TUI editor (`adesh editor`) |
| `mobile/bridge` | The Rust bridge for the mobile apps |
| `crates/adesh-wasm` | wasm32 bindings of the interpreter |

## Build profiles

`Cargo.toml` defines four custom profiles beyond the defaults:

- `release`: `opt-level = 3`, fat LTO, `codegen-units = 1`, panic abort, stripped, no debug info. This is what ships, and it is the slowest to build.
- `release-dev`: inherits the dev profile with `codegen-units = 256` and no LTO. Near-debug build times, for iteration.
- `bench`: inherits release but keeps debug symbols, so the Criterion benchmarks in `benches/benchmarks.rs` can be profiled.
- `release-pgo`: inherits release and keeps fat LTO, for profile-guided-optimization builds.

Use them with:

```bash
cargo build --release
cargo build --profile release-dev
cargo bench
```

## Feature flags

The root crate declares three features, all off by default:

- `mimalloc`: use the mimalloc global allocator instead of the system allocator.
- `allow_internal_network`: opt in to HTTP requests to localhost/internal network addresses (off for SSRF protection).
- `print-bench`: print benchmark output during runs.

Enable them as needed, e.g. `cargo build --features mimalloc`.

## Formatting and linting

Rust code is formatted with rustfmt and linted with Clippy:

```bash
cargo fmt --all
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

The workspace tunes the lint set in `Cargo.toml`: `[workspace.lints.clippy] all = "allow"` and `[workspace.lints.rust] warnings = "allow"`. Style lints are therefore informational, and CI's `-D warnings` passes against this tuned set. Match the surrounding code style rather than re-linting existing files, and keep formatting churn out of functional PRs (see [Patterns and conventions](how-to-contribute--patterns-and-conventions)).

## `build.rs`

The root `build.rs` (about 900 bytes) compiles two C helper sources into static libraries with `cc` on every non-wasm32 target:

- `src/backends/jit/native/print_helpers.c` → `print_helpers`
- `src/runtime/c_runtime/adesh_runtime.c` → `adesh_runtime`, which provides runtime symbols (`adesh_rt_range`, string concat, array, env, and args helpers) that AOT-compiled binaries resolve on Windows, Linux, macOS, and Android

It declares `cargo:rerun-if-changed` for both files, so edits to the C runtime trigger a rebuild.

## Code generators

Two in-language tools generate or normalize code:

- `adesh fmt`: the formatter in `src/toolchain/formatter/` (the `format`/`fmt` command in `src/main.rs`).
- `adesh docs`: the doc generator in `src/toolchain/docgen/`.

Both run on `.adesh` sources and are exercised by the test suite.

## CI

`.github/workflows/ci.yml` runs on every push and pull request on both `ubuntu-latest` and `windows-latest`, caching Cargo via `Swatinem/rust-cache`. Steps: formatting check, `cargo clippy --workspace --all-targets --all-features -- -D warnings`, `cargo test --lib`, `cargo build --bin adesh`, and `cargo test --tests` (Ubuntu only). Runs that only touch markdown, `docs/**`, logos, or license files are skipped, and a new push cancels the previous run. See [Development workflow](how-to-contribute--development-workflow) for what this means when you push.

## Release pipeline

Releasing is scripted per OS (installers, packages, artifacts) and launched from GitHub Actions. See [Release pipeline](deployment--release-pipeline) and `docs/RELEASE.md`.

## MCP server

`mcp/` exposes the `adesh`/`adl` toolchain to AI assistants over the Model Context Protocol and doubles as development tooling for driving compiler commands from an assistant. See [MCP integration](features--mcp-integration).

## Docs tooling

User documentation ships in two places: the markdown guides in `docs/` (hub: `docs/README.md`) and the Docusaurus site in `docs-website/`, published to Vercel. Behavior changes should update the markdown guide in the same PR (see [Development workflow](how-to-contribute--development-workflow)).
