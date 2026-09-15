# By the numbers

Data collected on 2026-09-15.

AdeshLang is a Rust workspace of about 870,000 lines across its source languages, with Rust alone at 289,686 lines in 799 files. The repository has 7 git commits (all from 2026-09-14 and 2026-09-15), 5 workspace crates, 72 example topic directories, and 41 markdown documentation pages. Every number below comes from a command run against the working tree on 2026-09-15; none are estimates.

## Size

Lines of code by language, counted with PowerShell over the whole repo, excluding generated and vendored build output (`target/`, `node_modules/`, `.git/`, `venv/`, `dist/`, `docs_out/`):

| Language | Files | Lines |
| --- | ---: | ---: |
| Rust (`.rs`) | 799 | 289,686 |
| C (`.c`/`.h`) | 429 | 224,276 |
| Markdown (`.md`) | 495 | 167,332 |
| Python (`.py`) | 300 | 66,048 |
| Adesh (`.adesh`) | 1,055 | 58,813 |
| TypeScript (`.ts`/`.tsx`) | 448 | 57,655 |
| Dart (`.dart`) | 28 | 5,978 |

Two caveats on the C and Python totals. 390 of the 429 C files (221,957 of the 224,276 lines) sit inside `ai/llama_cpp_repo`, a vendored copy of the llama.cpp project, and 9 more files (184 lines) are Flutter platform glue under `mobile/flutter/`. Project-owned C is 30 files and 2,135 lines, most of it in `examples/` and in `lib/adesh_aot_runtime.c` (the AOT runtime). Python is similar: 219 of the 300 files live in `ai/llama_cpp_repo`; excluding it, project Python is 81 files and 4,847 lines, spread across `ai/` (63 files), `mcp/` (7), `otherLangs/` (4), `examples/` (4), `tests/` (2), and `mobile/` (1).

The 1,055 `.adesh` files are mostly sample programs: 947 under `examples/`, 60 under `mobile/`, 15 under `src/` (the `.adesh` stdlib modules such as those in `src/stdlib/`), and 14 under `installer/`.

```mermaid
xychart-beta
    title "Lines of code by language"
    x-axis ["Rust", "Adesh", "TypeScript", "Python", "C", "Dart", "Markdown"]
    y-axis "Lines" 0 --> 300000
    bar [289686, 58813, 57655, 66048, 224276, 5978, 167332]
```

Source, test, and config files:

- 692 of the 799 Rust files are compiler and library sources under `src/`; the rest belong to `als/`, `editor/`, `mobile/bridge/`, `crates/adesh-wasm/`, `benches/`, and build scripts.
- `tests/` holds 62 integration test `.rs` files (53 at the top level, 61 containing `#[test]`), which is roughly one integration test file per 11 source files (692 / 62). 175 `src/` files, 25% of them, contain `#[cfg(test)]` unit-test modules.
- `benches/` has 2 Criterion benchmark files: `benchmarks.rs` and `collections_benchmark.adesh`.
- Config files: 5 `Cargo.toml` (one per workspace member), 12 `.toml` files in total, 5 `package.json`, and 58 YAML files (mostly CI workflows under `.github/` and `ai/` configs). The repo also has 1,415 `.json` files, but that count is inflated by vendored code.

## Activity

Git history cannot support a normal activity analysis. It was squashed to 7 commits, all dated 2026-09-14 (5 commits) and 2026-09-15 (2 commits): `e9296b2` (Initial Commit), `b1d5c2f` (refactor and cleanup across modules), three Clippy/CI fix commits (`1935518`, `bebef8f`, `81b1416`), the merge `3e06e98`, and `bf65d39` (license badge bump).

Since churn cannot be measured from git, file timestamps are the best proxy. The newest writes are in the interpreter and parsing hot paths, all on 2026-09-15: `src/execution/runtime_core/interpreter_core.rs` at 23:37, `src/parsing/hir_passes.rs` at 23:02, `src/parsing/compile_time_memory_safety/ownership.rs` at 22:58, `src/backends/aot/cranelift_impl/instructions/calls/builtins.rs` at 22:50, and a batch at 22:16 spanning `src/typesystem/type_system/statement_checking.rs`, `src/toolchain/cli/install.rs`, `src/runtime/abi/ops.rs`, `src/parsing/parser/classes.rs`, `src/ecosystem/project.rs`, and `src/backends/aot/cranelift_impl/linking.rs`.

Median last-write time by directory gives a rough sense of which areas were actively developed most recently: `src/`, `src/runtime/`, and `src/backends/` median 2026-08-16, `src/stdlib/` 2026-08-15, `src/ecosystem/` 2026-09-05, `editor/` and `als/` 2026-09-14, `ai/` 2026-09-14, `web_editor/` 2026-09-13. The compiler core under `src/` bulk-dates to mid-August 2026, while `editor/` and `als/` were touched as a group in mid-September, which matches the 2026-09-14 Clippy and test-fix commits.

## Bot-attributed commits

3 of the 7 commits (43%) list google-labs-jules[bot] as author: `1935518`, `bebef8f`, and `81b1416`, all fixing Clippy warnings, deprecations, and test failures. This is a lower bound on AI-assisted work: inline agent edits that never produce their own commit leave no trace, and the squashed history can fold bot-assisted changes into the human-authored commits.

## Complexity

Largest Rust files by line count across the workspace:

| Lines | File |
| ---: | --- |
| 22,089 (1,075 KB) | `src/execution/runtime_core/interpreter_core.rs` |
| 5,640 | `src/backends/aot/cranelift_impl/instructions/calls/builtins.rs` |
| 3,957 | `src/backends/jit/native/compiler.rs` |
| 2,940 (114 KB) | `als/src/adl.rs` |
| 2,890 (103 KB) | `src/semantics/engine.rs` |
| 2,865 | `src/backends/jit/native/runtime_bridge.rs` |
| 2,617 | `src/runtime/stdlib_src/collections/collections_builtins.rs` |
| 2,601 | `src/runtime/stdlib_src/http/api.rs` |
| 2,521 | `src/execution/bytecode/bytecode_old.rs` |
| 2,258 (83 KB) | `src/backends/mlir/gpu.rs` |

Beyond the top 10: `src/parsing/ast.rs` (1,971 lines, 71 KB), `src/runtime/nanvalue.rs` (1,870 lines, 71 KB), `editor/src/app.rs` (1,524 lines, 60 KB), and `src/main.rs` (1,381 lines, 58 KB).

Average code-file size per top-level directory (code files = `.rs`, `.adesh`, `.ts`, `.tsx`, `.py`, `.dart`):

| Directory | Code files | Lines | Avg per file |
| --- | ---: | ---: | ---: |
| `src/` | 706 | 263,320 | 373 |
| `als/` | 14 | 7,416 | 530 |
| `editor/` | 20 | 11,727 | 586 |
| `mobile/` | 95 | 7,150 | 75 |
| `crates/adesh-wasm/` | 1 | 244 | 244 |
| `ai/` | 688 | 110,089 | 160 |
| `mcp/` | 7 | 1,010 | 144 |
| `web_editor/` | 21 | 8,529 | 406 |
| `docs-website/` | 20 | 3,058 | 153 |

Workspace shape: 5 Cargo members (`adeshlang` at the root, `als`, `editor`, `mobile/bridge`, `crates/adesh-wasm`), 72 example topic directories in `examples/` (1,162 files, 947 of them `.adesh`), and 41 markdown pages in `docs/` (43 files total, with `gpu/` and `memory/` subsections).
