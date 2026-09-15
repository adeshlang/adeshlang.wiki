# Patterns and conventions

How the AdeshLang codebase is written: module layout, error handling, configuration, gating, and the style rules that actually apply here. Read this before changing code so your patch looks native.

## Module structure

- The crate root `src/lib.rs` documents the intended data flow in its header comment and re-exports the public API surface (`Interpreter`, `RuntimeConfig`, stdlib layers, ARC bridge functions).
- Top-level source directories are domains: `src/parsing/` (front end and safety), `src/semantics/`, `src/typesystem/`, `src/ir/`, `src/backends/`, `src/execution/`, `src/memory/`, `src/runtime/`, `src/stdlib/`, `src/cli/`, `src/ecosystem/`, `src/toolchain/`, `src/update/`, `src/testing/`, `src/utils/`.
- Each module has a `mod.rs` that lists children and often re-exports the important names. Match that pattern when adding a module.
- Feature areas that grew historically keep their original names (`wasm` vs `wasm_backend` are two different things: compiling `.adesh` to WASM vs the WASM linking machinery); do not rename casually, since docs and CLI flags reference them.
- The interpreter lives in `src/execution/runtime_core/` (re-exported as `runtime`); the ARC bridge used by AOT binaries is `src/execution/runtime_core/interpreter/arc_bridge.rs`.

## Error handling

- Compiler errors use the rich `LangError` type from `src/parsing/error.rs`, carrying location and context. `src/lib.rs` explicitly allows `clippy::result_large_err` for this reason. Return `LangError`-style errors from analysis passes instead of panicking or printing directly.
- CLI code paths print user-facing messages and exit with process codes; `src/main.rs` maps panics on the main execution thread to exit code 101, and the run watchdog terminates hung programs with exit code 124.
- The runtime uses panics sparingly; user programs raise language-level errors instead. Watchdog handling for hangs lives in `src/runtime/thread/` (`ADESH_RUN_TIMEOUT_MS`).

## Configuration

- `RuntimeConfig` in `src/toolchain/config/mod.rs` is the single source of truth for run options: backend, opt level, recursion optimization, dump options, stack/heap sizes, FFI imports, GPU settings, test settings. Extend it rather than adding new global state.
- Configuration is flag-driven on the CLI (`src/cli/` and `src/toolchain/cli/`) and environment-driven in a few well-known spots (for example `ADESHLANG_DISABLE_WARNINGS`, `ADESHLANG_NO_WARNINGS`, `ADESH_RUN_TIMEOUT_MS`, `ADESH_HOME`, `ADESH_TOOLCHAIN`). See [Configuration](reference--configuration).

## Conditional compilation

- Anything that cannot exist under `wasm32` is gated with `#[cfg(not(target_arch = "wasm32"))]`; the web editor builds the interpreter for `wasm32-unknown-unknown` via `crates/adesh-wasm`, so keep that boundary intact when adding native dependencies to the core.
- The GPU backend appears in `ExecutionBackend` only under `#[cfg(debug_assertions)]`; release builds do not expose it.
- Target-specific dependencies in `Cargo.toml` (TLS, compression, Cranelift, wasmtime, libffi) are grouped under `cfg` sections; add new native dependencies to the right section. Note that `libffi` is also cfg-gated off for Android, which is why the mobile bridge has no `call` FFI.

## Style and lints

- Formatting is rustfmt, enforced by CI (`cargo fmt --all -- --check`).
- Clippy runs with `-D warnings` in CI, but the workspace allows most style lints in `Cargo.toml` (`[workspace.lints]` sets `all = "allow"` and many individual allowances; `src/lib.rs` carries a long `#![allow(...)]` block with per-lint rationale comments). Practical consequence: clippy will not demand restructuring, but the lints that remain enabled must pass. Do not remove the allow blocks to "clean up"; CI expectations were tuned to them.
- Comments in this codebase frequently use `//!` module docs to explain data flow; continue that habit for new modules.
- Large files are normal in this codebase (the semantic engine, the MLIR GPU backend, and several editor files exceed 50 KB). Split only when there is a functional reason; see [Complexity hotspots](cleanup-opportunities--complexity-hotspots) for the known giants.

## Testing conventions

- Compiler unit tests sit next to the code as `#[cfg(test)]` modules (see the tests at the bottom of `src/toolchain/config/mod.rs` for the pattern).
- Language behavior changes require integration tests under `tests/`, organized by feature area (`tests/types/`, `tests/memory/`, `tests/regressions/`, and the root-level suites).
- New examples go in `examples/` and are automatically exercised by `tests/examples_integration.rs`; keep every example runnable.
- Tests written in `.adesh` run through `adesh run --test` (tags, fail-fast, backend conformance flags live on the same config).
- Cross-backend guarantees are tested by `tests/backend_semantic_equivalence.rs` and `tests/test_all_backends_input.rs`; if you change execution semantics, run those first.

## Language-source conventions

- `.adesh` files (examples, stdlib modules) follow the existing style in `examples/` and `src/stdlib/*.adesh`.
- Standard library modules written in `.adesh` live in `src/stdlib/`; Rust-native layers live in `src/stdlib/adesh_core`, `adesh_alloc`, `adesh_std`. Pick the layer that matches the dependency budget (core has none; alloc is zero-GC; std may use OS APIs).

## Documentation conventions

- User-facing behavior changes update `docs/` guides in the same PR (see `CONTRIBUTING.md`).
- This wiki cross-links pages with relative Markdown links; file references in backticks use full repo-root paths (for example `src/parsing/lexer.rs`) so they render as clickable source links.

## Things to avoid

- Do not add a second global configuration path when `RuntimeConfig` exists.
- Do not introduce unsafe code in the runtime without a documented safety argument; `unsafe` blocks in this repo are expected to carry comments.
- Do not depend on network state in tests; several suites (TLS, HTTP) run against local infrastructure only, and the `allow_internal_network` feature flag is off by default precisely to keep SSRF-adjacent behavior opt-in (see [Security](security)).
- Do not rename public CLI flags; they are documented in `docs/cli-guide.md` and consumed by `mcp/` and installers.
