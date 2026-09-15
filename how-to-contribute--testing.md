# Testing

AdeshLang has four test layers: Rust unit tests, Rust integration suites, examples exercised by an integration test, and the in-language `adesh` test runner. This page is the how-to; the machinery behind the in-language runner (backend matrices, JSON report schema, isolation contract) is mapped in [Testing infrastructure](systems--testing-infrastructure).

## Rust unit tests

Compiler internals carry `#[cfg(test)]` modules next to the code they test. Run them with:

```bash
cargo test --lib
```

A good example is the bottom of `src/toolchain/config/mod.rs`, which unit-tests `ExecutionBackend::from_str`, `OptLevel::from_str`, `GpuTarget::from_str`, and the `RuntimeConfig` builder.

## Integration suites

`tests/` at the repository root holds 53 integration test files plus ten feature-area suites:

- `tests/borrow/`: borrow checker behavior
- `tests/installer/`: installer behavior
- `tests/jit/`: JIT backend results
- `tests/lsp/`: language server behavior
- `tests/memory/`: runtime memory handling
- `tests/memory_safety/`: compile-time memory safety guarantees
- `tests/random/`: randomized input coverage
- `tests/regressions/`: fixed bugs kept as regression tests
- `tests/types/`: type system behavior
- `tests/url/`: URL handling

Run them with:

```bash
cargo test --tests
```

or a single file with `cargo test --test <name>`. CI runs the integration suites on Ubuntu only.

## Examples as tests

`tests/examples_integration.rs` compiles and runs every example under `examples/`. This keeps the example directories runnable, so any change that touches an example, or could break one, must keep them passing.

## In-language tests with `adesh run --test`

AdeshLang programs can define tests that run on the built-in runner implemented in `src/testing/`:

```bash
adesh run --test tests/your_file.adesh
```

Useful flags:

- `--test-name <name>`: run a single test, or a group prefix
- `--include-tags=<tag>`: run only tests with the matching tag(s)
- `--fail-fast`: stop at the first FAIL/PANIC/TIMEOUT
- `--nocapture`: show captured output for passing tests
- `--backend-check`: run across multiple backends and print a comparison matrix with inconsistencies
- `--format json`: machine-readable JSON report for CI integration

Each test runs in an isolated sandbox (fresh runtime, reset heap, deterministic seed, frozen clock) and normalizes to PASS/FAIL/PANIC/TIMEOUT/IGNORED. Behavior is configured through `RuntimeConfig` fields in `src/toolchain/config/mod.rs`: `run_tests`, `include_tags`, `test_name`, `fail_fast`, `backend_check`, `test_output_format`, and `test_nocapture`. See `docs/testing-guide.md` for the assertion-lowering and report details.

## Criterion benchmarks

Performance-sensitive code gets benchmarks in `benches/benchmarks.rs` using Criterion:

```bash
cargo bench
```

The bench profile inherits release settings but keeps debug symbols, so a benchmark can be profiled under a debugger.

## Backend equivalence

Because one program runs on many execution backends, dedicated conformance tests exist:

- `tests/backend_semantic_equivalence.rs`: same program, same result across backends
- `tests/test_all_backends_input.rs`: input handling across backends

`adesh run --test --backend-check` gives the same conformance view from inside the language.

## Python tests for `ai/` and `mcp/`

The `ai/` model pipeline and the `mcp/` server are Python packages with a `pyproject.toml` at each root. `ai/tests/` holds pytest tests for the AI pipeline. They are separate from the Rust suite and CI; run them with pytest inside the package's virtual environment.

## Where to put which test

- Language feature change (syntax, types, memory rules, stdlib): an integration file in `tests/<area>/`.
- Compiler unit (lexer, parser, type checker, backend): a `#[cfg(test)]` module next to the code.
- User-facing capability: add or update a runnable example in `examples/`.
- Performance-sensitive change: a Criterion benchmark in `benches/`.
- Fixed bug: a regression entry in `tests/regressions/`.

See also [Development workflow](how-to-contribute--development-workflow) for the pre-push checklist.
