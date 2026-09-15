# Testing infrastructure

AdeshLang tests in two worlds: a built-in `adesh run --test` runner that executes `.adesh` test functions with tags, fail-fast, and cross-backend conformance checking, and the standard Rust test suites (`#[cfg(test)]` unit tests, 53 top-level integration files in `tests/` plus feature-area suites, Criterion benchmarks) that run in CI. This page is the infrastructure map: where the runners live and what they do. For how to write and run tests as a contributor, see [Testing](how-to-contribute--testing).

## World 1: the built-in `.adesh` test runner

`src/testing/` implements the language-level test runner, invoked as `adesh run --test <file> [test_name]` (flags documented in `src/toolchain/cli/args.rs` around lines 762-780).

### Harness: `src/testing/mod.rs`

- `TestStatus` normalizes outcomes to `PASS`, `FAIL`, `PANIC`, `TIMEOUT`, `IGNORED`; `TestSummary` counts them and `is_success()` requires zero failures, panics, and timeouts.
- `collect_tests` scans the parsed AST for functions flagged `is_test` and reads `@tag(...)` decorators into `TestInfo` (name, `should_ignore`, `expect_fail`, per-test timeout, tags).
- `TestRunOptions` carries the runner knobs: `fail_fast`, `include_tags`, `test_name`, `default_timeout` (5 seconds), `backend_check`, `json_format`, `no_color`, a `deterministic_seed` (0xD00DFEED by default), a frozen unix timestamp, `quiet`, and `nocapture`.
- `run_tests` filters by test-name prefix (Rust-style `foo::bar` group matching), picks either one backend or `all_execution_backends()` (Interpreter, Jit, NativeJit, Bytecode, Mixed) for `--backend-check`, executes each test through the `BackendTestExecutor` trait, and composes results. A test marked `expect_fail` that fails becomes a pass; `fail_fast` stops at the first FAIL/PANIC/TIMEOUT.
- Output comes in two forms: a human-readable summary and result lines (`render_result_line`, `format_test_summary`), and `to_json_report` producing a JSON payload with summary, per-test statuses, expect-fail flags, and the backend matrix for CI consumption (`--format json`).
- For `--backend-check`, `build_backend_matrix` produces a per-test row across backends and a list of inconsistencies (tests whose status differs between backends), rendered as an ASCII matrix.

### Executor: `src/testing/executor.rs`

`InterpreterTestExecutor` implements the actual execution. For each test it creates a fresh `Interpreter` (test isolation), calls `set_skip_main(true)` so the file's `main()` is not run, loads the module through `ModuleLoader`, then lexes/parses/evaluates a call to the test function. Execution is wrapped in `panic::catch_unwind`; a `StdoutCapture` guard collects program output, and the result is mapped to `Pass` (Ok), `Fail` (message, including assertion failures), or `Panic` (downcast panic message). Today only the Interpreter backend runs for real; other backends in the check matrix are reported as `IGNORED` ("backend not yet implemented"), which keeps the matrix meaningful while the backend executors catch up.

### Stdout capture: `src/testing/stdout_capture.rs`

`StdoutCapture` redirects stdout and stderr of the program under test to a temporary file: on Unix via `dup`/`dup2` on fds 1 and 2, on Windows via `SetStdHandle(STD_OUTPUT_HANDLE/STD_ERROR_HANDLE)`, with a no-op fallback elsewhere. `stop()` flushes, restores the original handles, and returns the captured text; the `Drop` impl restores handles even if `stop()` was never called. This is how passing tests stay quiet unless `--nocapture` is set.

## World 2: Rust test suites

The compiler and runtime are tested with ordinary Cargo tests throughout `src/` (`#[cfg(test)]` modules, for example in `src/testing/mod.rs`, `src/toolchain/manifest.rs`, `src/toolchain/resolver.rs`, `src/execution/vm/mod.rs`) and with integration tests in `tests/`.

### Layout of `tests/`

The directory holds 53 top-level `.rs` integration files plus 10 feature-area subdirectories (`tests/borrow/`, `installer/`, `jit/`, `lsp/`, `memory/`, `memory_safety/`, `random/`, `regressions/`, `types/`, `url/`, 62 `.rs` files in total). The top-level files cover:

- Cross-backend and ABI semantics: `backend_semantic_equivalence.rs` (runtime ABI operations produce identical results across backends), `test_all_backends_input.rs` (the input subsystem, including `input.mock`, `input.confirm`, `input.password`, `input.checkbox`, `input.radio`, `input.select`, `input.fuzzy`, sliders, pickers, and `input.form`).
- Language features: `interpreter_features.rs`, `jit_features.rs`, `native_jit_tests.rs`, `generics_and_interfaces.rs`, `ownership.rs`, `async.rs`, `defer_tests.rs`, `defer_validation_tests.rs`, `associated_datatype_methods.rs`, `decorator_tests.rs`, `recursion_opt.rs`, `simd_parallel_tests.rs`, `tls_test.rs`, `thread_runtime.rs`, `thread_stress.rs`, `production_concurrency_tests.rs`, `production_oop_and_inheritance_tests.rs`.
- Memory and safety: `memory_allocator.rs`, `production_memory_safety_tests.rs`, `test_memory_diagnostics.rs`, `arc_tests.rs`, `borrow_error_test.rs`, plus the `memory/`, `memory_safety/`, and `borrow/` suites.
- Stdlib and ecosystems: `collections_integration.rs`, `array_system_tests.rs`, `compression_test.rs`, `crypto_tests.rs`, `encoding_tests.rs`, `json_spec_test.rs`, `tls_test.rs`, `simd_parallel_tests.rs`, `production_stdlib_io_tests.rs`, `production_real_world_usecases_tests.rs`, `test_websocket_stdlib.adesh`, `adl_ecosystem.rs`.
- Integrations: `abi_ffi_integration.rs`, `adesh_alloc_integration.rs`, `adesh_core_integration.rs`, `gpu_integration_e2e.rs`, `gpu_validation.rs`, `feature_tests.rs`, `error_messages.rs`, `diagnostics.rs`, `phase_7_integration.rs`, `phase_7_benchmarks.rs`, `phase_7_stress_tests.rs`, `random_tests.rs`, `day1_regressions.rs`, `production_type_soundness_tests.rs`, `production_pattern_matching_error_tests.rs`.

### Examples as tests

`tests/examples_integration.rs` is the examples-as-tests harness: it resolves the built `adesh` binary (via `CARGO_BIN_EXE_adesh`, `CARGO_BIN_EXE_adeshlang`, or `target/debug/adesh(.exe)`), runs each example in `examples/tests/*.adesh` with `adesh run`, and asserts on the captured stdout, allowing both single-line and multi-line print separations where relevant.

### Benchmarks

`benches/benchmarks.rs` is the Criterion suite (`cargo bench`). Groups cover `value_clone` (numbers, bools, strings, arrays in two sizes, objects), `string_interning`, plus lexer, parser, HIR lowering, phase passes, the unified safety pass, and other compiler hot paths. Each group benchmarks through `black_box` to prevent dead-code elimination, keeping the interpreter and safety pipeline honest about regressions.

## What CI runs

`.github/workflows/ci.yml` runs on push and pull request (paths-ignore for `**.md`, `docs/**`, and license files) across a `ubuntu-latest` + `windows-latest` matrix:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `cargo test --lib` (both OSes)
- `cargo build --bin adesh` (both OSes)
- `cargo test --tests` (ubuntu only; the full integration suite)

So formatting, warnings-as-errors linting, the library unit tests, and a binary build are enforced on both platforms, and the heavyweight integration suites run on Linux. The language-level `adesh run --test` runner and the Criterion bench suite are local tooling; CI gates on the Rust-level gates above. The workflow keeps `ADESH_REPO: adeshlang/adeshlang` as a single overridable destination variable for the repository migration.

## Relationship to the docs

`docs/TESTING.md` (about 65 KB, consolidated from earlier root-level guides) and `docs/testing-guide.md` are the human-facing manuals: they walk ALS testing across editors (VS Code, Neovim, Helix), the feature checklist, and backend-specific test workflows. The wiki [Testing](how-to-contribute--testing) page is the contributor guide; this page is the map of the machinery itself.

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/testing/mod.rs` | Runner core: statuses, tags, filters, timeout, backend matrix, text/JSON output |
| `src/testing/executor.rs` | `InterpreterTestExecutor`: fresh interpreter per test, module load, panic capture |
| `src/testing/stdout_capture.rs` | Cross-platform stdout/stderr capture (dup2 / SetStdHandle) |
| `src/toolchain/cli/args.rs` | `--test`, `--test-name`, `--fail-fast`, `--nocapture`, `--backend-check`, `--format json`, `--tags` flags |
| `tests/backend_semantic_equivalence.rs` | ABI-level backend equivalence checks |
| `tests/test_all_backends_input.rs` | Input subsystem tests, including `input.mock` |
| `tests/examples_integration.rs` | Runs `examples/tests/*.adesh` against the built binary |
| `benches/benchmarks.rs` | Criterion benchmark groups for the compiler and runtime |
| `.github/workflows/ci.yml` | fmt, clippy -D warnings, `cargo test --lib`, binary build, integration tests |
| `docs/TESTING.md`, `docs/testing-guide.md` | Human testing guides |

## Entry points for modification

- Add a runner feature (new status, new filter, backend matrix work): `src/testing/mod.rs`, then expose it through the flags in `src/toolchain/cli/args.rs`.
- Make another backend execute Real tests in `--backend-check`: extend `InterpreterTestExecutor` in `src/testing/executor.rs` to dispatch to the JIT/bytecode engines instead of returning "not yet implemented".
- Tighten or relax capture: `src/testing/stdout_capture.rs`.
- Add an integration suite: a new file in `tests/` or a new subdirectory; CI picks it up automatically via `cargo test --tests`.
- Add benchmarks: new `criterion_group` entries in `benches/benchmarks.rs`.
- Change CI gates: `.github/workflows/ci.yml` (matrix OSes, clippy level, which suites run where).
