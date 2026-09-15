# Pitfalls

The places where an innocent-looking change breaks a build, fails CI, or silently violates the language's guarantees. Each item below was verified against the current tree. When a trap needs a workaround, the workaround is listed with it.

## A native dependency can break the wasm build

The library compiles to wasm32 for the web editor, and wasm32 has no native OS to lean on. `Cargo.toml` keeps every dependency that assumes a real machine behind the `[target.'cfg(not(target_arch = "wasm32"))'.dependencies]` section: compression (flate2, zstd, zip, tar, and more), the TLS stack (rustls and friends), tokio and quinn, the TUI stack (crossterm, ratatui), mimalloc, rpassword, libloading, libc, windows-sys, the whole Cranelift family, and wasmtime. The only wasm32-side dependency is `getrandom` with its `js` feature. `src/lib.rs` applies the same discipline in code: `pub mod cli` is behind `#[cfg(not(target_arch = "wasm32"))]`, and so are the AOT runtime bridge re-exports.

The consumer is `crates/adesh-wasm` ("WebAssembly runtime for Adesh programming language"), a workspace member that builds the library as a `cdylib` for the browser.

The trap: adding a dependency to the plain `[dependencies]` section, or a module without a cfg gate, compiles and tests fine on your desktop and breaks the wasm build, which CI does not currently build. The rule: native-only dependencies and modules get gated, mirroring the existing cfg sections in `Cargo.toml` and `src/lib.rs`. Details on the wasm target: [Web editor](apps--web-editor).

## The GPU backend exists only in debug builds

`#[cfg(debug_assertions)]` gates the `Gpu` variant of `ExecutionBackend` in `src/toolchain/config/mod.rs`, the `"gpu" | "mlir-gpu"` strings in its `from_str`, and the `--gpu` flag parsing in `src/toolchain/cli/args.rs`. Even the help text hides the GPU options unless `cfg!(debug_assertions)`. In a release binary, `--gpu` does not exist.

Two consequences. First, GPU behavior reported from a debug build may not reproduce from a release build, because the release build has no GPU path at all. Second, if you add GPU CLI surface or tests, gate them the same way; the CLI tests in `src/toolchain/cli/args.rs` are `#[cfg(debug_assertions)]` for exactly this reason. Background: [GPU compute](features--gpu-compute).

## Clippy will not settle your style arguments

Two facts interact here, and both are worth knowing precisely.

First, the permissive side: the workspace lint table in `Cargo.toml` (`clippy::all = "allow"`, `warnings = "allow"`) silences most lints during plain local `cargo check` and `cargo clippy`, and `src/lib.rs` adds about 90 crate-level allows for specific lints, each with a short stated reason.

Second, the enforced side: CI runs `cargo clippy --workspace --all-targets --all-features -- -D warnings`, and that trailing flag overrides the Cargo lint table. Verified empirically against this exact configuration: a lint allowed only via the `[lints]` table still fails under `-D warnings`, while a lint allowed via an in-source `#![allow]` attribute stays silent. So the practical rule is: the ~90 allows in `src/lib.rs` define what CI will never enforce (match the surrounding code for those), and everything else, new rustc warnings, deprecations, and non-allowed clippy lints, fails the build. The 2026-09-14 commits are literally "Fix Clippy errors, deprecations, and test failures". Formatting is separately enforced via `cargo fmt --all -- --check`.

Details: [Design decisions](background--design-decisions), [How to contribute](how-to-contribute--development-workflow).

## The eleven-backend parity burden

Because every backend consumes the same VIR and the same unified ABI, a change to shared semantics ripples into all eleven backends at once. The relevant suites, and what each actually covers:

- `tests/backend_semantic_equivalence.rs`: checks the unified ABI operations (arithmetic, comparison, coercion) that all backends share.
- `tests/test_all_backends_input.rs`: despite the broad name, it targets the `input` module (mocked prompts, passwords, forms), including parity cases for the interpreter, JIT, and NativeJIT input paths.
- `tests/native_jit_tests.rs` and `tests/day1_regressions.rs`: NativeJIT parity and regression cases, including output-formatting parity between NJIT and AOT.
- `src/testing/`: the in-language test framework with its `--backend-check` backend matrix comparison mode.

Also note the CI split: `cargo test --lib` runs on both ubuntu and windows, while the integration suites (`cargo test --tests`) run on ubuntu-latest only (`.github/workflows/ci.yml`). If you change a builtin in `src/backends/common/builtins/`, an ABI operation, or output formatting, run the integration suites locally before pushing. Details: [Testing infrastructure](systems--testing-infrastructure), [Execution backends](features--execution-backends).

## Examples are tests

`tests/examples_integration.rs` builds the `adesh` binary, runs `adesh run` on programs under `examples/tests/`, and asserts on their stdout. An example that stops printing what it used to print fails the ubuntu integration job. Treat `examples/` changes with the same care as `tests/` changes, and when you add a language feature, adding or updating an example doubles as a regression test. Details: [How to contribute](how-to-contribute--testing).

## Markdown changes never trigger CI

`.github/workflows/ci.yml` sets `paths-ignore` on both push and pull_request for `**.md`, `docs/**`, `Logo/**`, `LICENSE`, `THIRD_PARTY_LICENSES/**`, `.gitignore`, and `.gitattributes`. Two consequences. A docs-only change gets no build validation at all, so a broken relative link in docs ships unnoticed; and a pull request that mixes code and docs does trigger CI, because the ignore only applies when every changed path is ignored. Never assume a green checkmark says anything about a docs-only change.

## Git history is 7 commits; blame is not archaeology

The history was squashed on 2026-09-14: `e9296b2 Initial Commit` plus a handful of fix commits, with PR #1 and a badge update landing on 2026-09-15. Everything older is gone from git. `git blame` and `git log` can tell you which of those seven commits touched a line, and nothing else. For archaeology, use the consolidated docs under `docs/` (each keeps its original files as `## Source:` section markers), the legacy page `docs/india-lang-legacy.md`, and the old wiki in `overview/`. See [Migration context](background--migration-context).

## Giant single files

A few files are too large to read end to end:

| File | Approximate size |
| ---- | ---------------- |
| `src/execution/runtime_core/interpreter_core.rs` | ~22,000 lines (~1.1 MB) |
| `src/backends/aot/cranelift_impl/instructions/calls/builtins.rs` | ~5,600 lines |
| `src/backends/jit/native/compiler.rs` | ~4,000 lines |
| `src/semantics/engine.rs` | ~2,900 lines |
| `src/backends/mlir/gpu.rs` | ~2,300 lines |

Navigation tips: start from the module map in `src/lib.rs` (it names what each top-level module does), read the doc comment at the top of the file you are entering, and use symbol search rather than scrolling. The interpreter core in particular is split across `src/execution/runtime_core/interpreter/` submodules; prefer extending those over growing `interpreter_core.rs` further.

## Root files that look committed but are not

The working tree contains files a newcomer might take for repository content:

- `.env` at the repo root and `ai/.env` each hold a `HF_TOKEN` line. They are not committed: `git ls-files` shows no `.env` tracked, and `.gitignore` covers `.env`, `.env.local`, and `.env.*.local`.
- `docs-website/.env` holds a Google Analytics ID, likewise untracked.
- `test.out` at the repo root is a 5.3 MB capture of interpreter output (5,292,544 bytes), also untracked (`.gitignore` line 17).

Reported factually: these are local working files, not committed secrets. The trap is the inverse assumption: when you need a file's provenance, check `git ls-files <path>` before believing anything about it, and never add real credentials to a new file whose name the ignore patterns do not already cover. Details: [Security](security).

## Empty and stub modules

Two paths in `src/` look load-bearing and are not:

- `src/core/` exists on disk but is empty. `src/lib.rs` records why: `// pub mod core; // removed: no core module present`.
- `src/types/mod.rs` is a 196-byte backward-compatibility re-export of `crate::typesystem::*`; the actual type model lives in `src/typesystem/`.

Do not assume either directory is the place to edit type machinery. Grep for the symbol you want (the real definitions are in `src/typesystem/`), and be equally careful when linking others to code: a path that exists is not necessarily a path that matters.
