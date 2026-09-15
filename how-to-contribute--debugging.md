# Debugging

This page is a runbook for diagnosing program and compiler problems. It covers diagnostic output, IR dumps, timing and memory flags, FFI tracing, hangs, panics, and environment repair. The compiler's own diagnostics and the `als` language server cover most cases before you reach for a Rust debugger.

## Reading `LangError` diagnostics

Parser and compiler errors surface as `LangError` (see `src/parsing/error.rs`): colored output with file, line, column, the offending snippet, caret markers, related locations, and optional hints or notes. Locations use the clickable `path:line:col` format (1-based) and print on their own `-->` line, so terminals and IDEs can jump straight to the error site. The parser side of this surface is described in [Parsing](systems--parsing).

## Seeing what the compiler produced

IR dump flags print each pipeline stage to stdout:

```text
--dump-ast   --dump-hir (--dump-ir)   --dump-mir
--dump-vir   --dump-lir               --dump-mlir
--dump-bytecode  --dump-cfg           --dump-all
```

`--dump-all` prints every stage at once. To write a dump to a file instead of the terminal, use the write variants (`--dump-ast-write`, `--dump-hir-write`, `--dump-vir-write`, `--dump-lir-write`, `--dump-mlir-write`, `--dump-cfg-write`); each auto-generates a filename when none is given. The stages are described in [Intermediate representations](systems--intermediate-representations); if a stage looks wrong, bisect by dumping the adjacent stages.

## Timing, memory, and verbosity

- `--profile` (alias `--time`) prints phase timing.
- `--show-memory` prints memory usage statistics after execution; `tests/test_memory_diagnostics.rs` exercises this surface.
- `--verbose` and `--debug` increase compiler output; `--disable-warnings` silences warnings.
- The environment variables `ADESHLANG_DISABLE_WARNINGS` and `ADESHLANG_NO_WARNINGS` both pre-enable `disable_warnings` (see `RuntimeConfig::default` in `src/toolchain/config/mod.rs`).

## FFI debugging

`--ffi-debug` enables verbose FFI call logging and resolution tracing. The `-L` flag adds library search paths and `-l` links libraries for FFI resolution; these map to the `lib_paths` and `link_libs` fields of `RuntimeConfig`. FFI mechanics are covered in [FFI](features--ffi).

## Hangs and the watchdog

Programs that run past a deadline are killed by the CLI watchdog in `src/runtime/thread/mod.rs` (`boot_cli_watchdog`, backed by `install_process_watchdog`). Set the deadline with the `--timeout` flag or the `ADESH_RUN_TIMEOUT_MS` environment variable; the watchdog prints a message and exits 124. On Windows, JIT- or networking-heavy integration tests can hang under the parallel test harness; run them single-threaded with `cargo test --tests -- --test-threads=1` if a hang reproduces there.

## Panics

The CLI runs the program on a spawned main thread in `src/main.rs`. If that thread panics, `adesh` prints `Error: Main execution thread panicked` and exits with code 101. A good panic report includes the failing snippet, the backend used, and the IR dump output for the failing stage.

## Stack overflow guard

The runtime starts with a 128 MB stack by default (`RuntimeConfig::default` in `src/toolchain/config/mod.rs`) and grows adaptively up to a 1 GB maximum. If a deep program overflows, adjust the limit per program with `--stack-size` (e.g. `--stack-size 64M`).

## Editor and ALS diagnostics

The TUI editor (`adesh editor`) and the `als` language server surface the same diagnostics interactively: hover signatures, live errors and warnings, formatting, and go-to-definition. Running `als` from an editor against a test file (see `docs/TESTING.md`) is often the fastest way to iterate on a language change. See [Adesh editor](apps--adesh-editor) and [Language server](apps--als) for setup.

## Environment and toolchain repair

- `adesh doctor` inspects toolchain and system health; `adesh env` prints paths and toolchain details; `adesh repair` attempts automatic fixes.
- If the native toolchain is missing or corrupted, reinstall it with `adesh toolchain install --system` (add `--build-mlir-source` only if you need the MLIR GPU tools, at 30-90 minutes). Toolchain internals are covered in [Toolchain and self-update](systems--toolchain-and-update).
- `adesh gpu-check` probes GPU devices and MLIR toolchain compatibility for the GPU backend.

## Common error patterns

- Borrow checker rejections (ownership, move, or lifetime errors): see the rules in [Memory safety](systems--memory-safety).
- Type mismatches and inference surprises: see [Type system](systems--type-system).
- Results that differ across backends: see [Execution engine](systems--execution-engine) and the backend equivalence tests in [Testing](how-to-contribute--testing).
