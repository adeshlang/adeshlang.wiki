# Dead ends

An inventory of empty modules, stale files, and naming leftovers, each verified on 2026-09-15 with a directory listing, a `git ls-files` query, or ripgrep. One correction to the working notes that motivated this page: most of the suspicious directories are properly covered by `.gitignore` and were never committed. The genuinely tracked debt is a short list.

## Tracked debt

| Item | Status | Evidence | Suggested action |
| --- | --- | --- | --- |
| `src/core/` | empty | Zero files on disk; `src/lib.rs:118` reads `// pub mod core; // removed: no core module present` | Delete the directory; git never tracked it |
| `src/types/mod.rs` | stub, still load-bearing | 196 bytes re-exporting `crate::typesystem::*` ("moved to `crate::typesystem`", per its own docs); declared at `src/lib.rs:130`; 34 internal call sites still use `crate::types::` | Keep as a documented shim until callers migrate, or fold the re-export into `src/lib.rs` |
| `tests/test.py` | tracked, stale | Runs `target/release/indialang.exe` against `examples/*.ind`; the actual binary is `adesh` (per `Cargo.toml`), `examples/` contains zero `.ind` files, the binary on disk does not exist, and the test class is named `IndiaLangTest`. The only reference anywhere is `docs/language-reference.md:185` | Rewrite against the current binary or delete it, and fix the doc line that presents it as the end-to-end check |
| `tests/test_mcp.py` | tracked, orphaned from CI | Working MCP server tests importing `mcp/adesh_mcp/server.py`; `.github/workflows/ci.yml` runs only cargo fmt, clippy, `cargo test --lib`, a binary build, and `cargo test --tests` on Linux, and no workflow references the file by name | Wire a Python job into CI, or document how to run it |
| `tests/types/type_layout_tests.rs` | tracked, never compiled | No `mod type_layout_tests;` declaration exists anywhere in `tests/`; the only occurrence of the name is its own inner `mod type_layout_tests {` at line 4. `tests/types/mod.rs` uses an inline `mod tests` instead | Declare it from `tests/types/mod.rs` or fold its tests into `mod.rs` |
| `installer/windows/msi/staging/windows-x86_64/std/` | tracked duplicates | 14 `.adesh` files, SHA-256 identical to their `src/stdlib/` counterparts (14 of 14 match, including `Time.adesh` at 52.7 KB in both places) | The MSI pipeline needs a staged tree, but hand-copied files drift silently; generating the stage at build time would remove the sync risk |
| `todo_app/` | tracked sample app at root | Five files, present since the initial commit | Harmless; would sit more naturally under `examples/` |
| `src/backends/wasm_backend/old.rs` | legacy, still compiled | 63,845 bytes, 1,513 lines; header: "WASM (MVP) Code Generator"; declared `pub mod old;` in `src/backends/wasm_backend/mod.rs`; no internal references to the module | Remove or archive once `src/backends/wasm/compiler.rs` (86.8 KB) covers the same ground |
| `src/execution/bytecode/bytecode_old.rs` | misnomer: this is the bytecode module | 2,602 lines implementing the v1 stack and v2 register compilers; `src/execution/bytecode/mod.rs:9` re-exports it wholesale "for backwards compatibility"; carries `#![allow(dead_code, unused_variables, unused_assignments)]` | Rename it and narrow the allow attributes; the name says old, the code is current |
| `src/backends/wasm/` vs `src/backends/wasm_backend/` | legacy pair, both live | `src/backends/mod.rs:24,26` declares both; the header comment documents only `wasm_backend` ("WebAssembly compilation and linking"); `wasm/` holds `compiler.rs`, `encoder.rs`, `instructions.rs` and re-exports `compile_to_file` and `write_js_loader`; `wasm_backend/` holds `linker.rs` (39.9 KB) plus `old.rs` and re-exports `super::wasm::*` | A rename that separates the roles (emitting WebAssembly vs linking it) would remove the confusion; no behavior change needed |
| `src/parsing/ownership.rs`, `src/parsing/ownership_enhanced.rs`, `src/parsing/compile_time_memory_safety/ownership.rs` | three ownership implementations | The safety gate calls the first: `src/parsing/unified_safety_pass.rs:305,319` invokes `parsing::ownership::check_ownership` and `check_move_semantics`; `ownership_enhanced.rs` (209 lines) is re-exported at `src/semantics/mod.rs:29`, but its `CfgMoveTracker` is used only inside its own file; the third (22,719 bytes) belongs to the compile-time memory-safety subsystem | Consolidation is a real project, not a quick fix; even renaming the modules to reflect their roles would help anyone reading the safety pipeline |

## Checked and found not dead

| Item | Status | Evidence | Suggested action |
| --- | --- | --- | --- |
| `src/backends/llvm/` | live, test-reachable | Two files, `mod.rs` (2,156 bytes) and `lowering.rs` (22,625 bytes): a Phase 7.3 VIR-to-LLVM-IR lowerer. Nothing inside `src/` calls `backends::llvm`, but `tests/phase_7_integration.rs:11` does | Keep; worth documenting that it is reached through the library API and tests, not the CLI |
| `tests/types_integration.rs` | thin but working | The 11-byte file reads `mod types;` and pulls in `tests/types/mod.rs` (7,126 bytes), which contains real inline tests | Leave alone |
| `tests/__pycache__/` | local only, not committed | Contains `test_mcp.cpython-314.pyc`; `git ls-files tests/__pycache__` returns nothing and the `.gitignore` rule `__pycache__/` covers it | Delete locally if you like; there is nothing to fix in the repo |

## Local-only clutter (never tracked)

These directories exist on the working machine, are covered by `.gitignore`, and are absent from the git index. Cloners never see them; they only cost local disk:

| Item | Measured on 2026-09-15 |
| --- | --- |
| `test.out`, `test.lib` | 5,292,544 bytes and 4,942 bytes at repo root; covered by the `test.out` and `*.lib` ignore rules |
| `dist/` | 36 files, 749.9 MB (per-platform directories plus a 280.9 MB Windows zip) |
| `release/` | 4 files, 634.7 MB (0.3.0 portable zip, setup exe, an Android APK, and `SHA256SUMS.txt`) |
| `target-docker-x86_64/`, `target-docker-aarch64/` | 945.9 MB and 920.4 MB of Docker build targets |
| `ai/llama_cpp_repo/` | 3,607 files, 164.9 MB: a vendored copy of the llama.cpp server, ignored via the `ai/llama_cpp_repo/` rule |
| `downloads_web/`, `docs_out/` | Tiny: a CNAME plus three web files; and an `app.js`, `index.html`, `style.css` |
| `otherLangs/` | 18 scratch comparison scripts in JS, Python, C, and C++ |
| `demo_project/` | 12 files, 3.3 MB; no references from `tests/` or `src/` (verified with ripgrep) |
| `.adesh_cache/` | 94 files, 0.7 MB |
| `.adl/` | Empty directory at repo root |

All of it can be deleted to reclaim roughly 3.4 GB. Nothing in this table is inside the repository.

## Secrets note

None of the `.env` files are tracked. `git ls-files` returns nothing for `.env`, `ai/.env`, and `docs-website/.env`; the `.gitignore:9` rule (`.env`) covers the first two and the `/docs-website` rule covers the third. Contents were inspected without quoting values: the root `.env` and `ai/.env` each hold a single `HF_TOKEN` key whose 37-character value does not match common placeholder patterns, so it should be treated as a real credential. It never entered git, which is the right outcome; the remaining hygiene steps are to keep it out of any tracked file and to rotate it if it was ever exposed anywhere else. The `docs-website/.env` holds a `GOOGLE_ANALYTICS_ID`, a value that is public by design in served pages. See [Security](security).

## The short version

The ignore rules are doing their job; the multi-gigabyte directories never touched the repo. What deserves attention fits in one line each: delete empty `src/core/`, resolve stale `tests/test.py`, wire `tests/test_mcp.py` into CI or document it, compile or fold `tests/types/type_layout_tests.rs`, generate the installer staging instead of committing copies, and untangle the `wasm`/`wasm_backend` and `ownership` names. See [Complexity hotspots](cleanup-opportunities--complexity-hotspots) for where the code itself is heavy, and [Todos and fixmes](cleanup-opportunities--todos-and-fixmes) for the inline markers.
