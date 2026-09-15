# Development workflow

This page walks the branch, build, test, and pull request cycle for a change to AdeshLang. The project is a Cargo workspace (see [Tooling](how-to-contribute--tooling) for the layout), and anything you push must pass the CI checks on both Ubuntu and Windows.

## Prerequisites

- Rust 1.70+ (Edition 2024) and Cargo, installed via rustup.
- A C compiler or linker for native linking and FFI (GCC, Clang, MSVC, or MinGW).
- The pinned native toolchain (LLVM/Clang/LLD 23.1.1 + MLIR) for AOT and GPU work. It ships with the installers; after building the compiler you can fetch it any time:

```text
./target/debug/adesh toolchain install --system
```

The `--build-mlir-source` variant also builds the MLIR GPU tools and takes 30-90 minutes; most development does not need it.

## Fork and clone

```bash
git clone https://github.com/<your-username>/adeshlang.git
cd adeshlang
git remote add upstream https://github.com/adeshlang/adeshlang.git
git checkout -b my-feature
```

Branch names are free-form but descriptive (`fix-borrow-edge-case`, `add-vec-method`). Keep one logical change per branch so the PR stays reviewable.

## Building

```bash
cargo build            # debug build, fast
cargo build --release  # optimized, but fat LTO makes this slow
```

The release profile uses fat LTO, `codegen-units = 1`, panic abort, and stripping, so a release build is noticeably slower than a debug build. For release-grade features without the LTO wait, `cargo build --profile release-dev` exists (see [Tooling](how-to-contribute--tooling)).

## Pre-push checklist

Run the same checks CI runs before pushing:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --lib
cargo test --tests
```

Notes:

- `tests/examples_integration.rs` runs every example under `examples/`, so keep any example you touch runnable (see [Testing](how-to-contribute--testing)).
- Clippy runs against the workspace's tuned lint set: `[workspace.lints]` in `Cargo.toml` allows style lints, so match the surrounding code instead of re-linting it (see [Patterns and conventions](how-to-contribute--patterns-and-conventions)).

## Committing

Commit messages are imperative and describe the change itself, for example `Fix borrow checker edge case in closure captures`. Avoid unrelated formatting churn in the same commit.

## Opening a pull request

1. Push the branch to your fork: `git push origin my-feature`.
2. Open a PR against the `main` branch of `adeshlang/adeshlang`.
3. Fill out the PR description: what changed, why, and how it was tested.
4. Wait for CI and fix anything that fails before requesting review.

Checklist from `CONTRIBUTING.md`:

- `cargo fmt --all -- --check` passes
- `cargo clippy --workspace --all-targets --all-features -- -D warnings` passes
- `cargo test --lib` and `cargo test --tests` pass
- New or changed behavior is covered by tests
- Documentation in `docs/` updated where relevant

## What CI runs

`.github/workflows/ci.yml` runs on both `ubuntu-latest` and `windows-latest`:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `cargo test --lib`
- `cargo build --bin adesh`

The integration suites (`cargo test --tests`) run on Ubuntu only. The workflow skips runs that touch only markdown, `docs/**`, logos, or license files, and a new push cancels the previous run.

## Version-sensitive content

If a change alters documented behavior (language reference, type system guide, memory safety guide, README badges), update those documents in the same PR. The docs hub is `docs/README.md`, and a new user-facing capability usually also wants a runnable example under `examples/`.

Related pages: [Testing](how-to-contribute--testing), [Debugging](how-to-contribute--debugging), [Patterns and conventions](how-to-contribute--patterns-and-conventions).
