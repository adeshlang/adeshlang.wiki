# Lore

AdeshLang did not begin as AdeshLang. The repository's own files show a language that started in November 2025 as IndiaLang, a dynamically typed scripting language with `.ind` source files and JavaScript-like syntax, which appears to have passed through a MyLang identity before settling into the statically typed, zero-GC systems language released as v0.3.0 on September 15, 2026. Because the visible git history only reaches back to a squashed "Initial Commit" dated 2026-09-14, this timeline is reconstructed from file modification timestamps and the consolidated records in `docs/`.

A note on method: all seven commits in `git log` carry dates of 2026-09-14 or 2026-09-15, so every earlier date below comes from two surviving sources. File timestamps survive a history squash, and the docs consolidated on 2026-08-29 absorbed the changelogs, release notes, and 71 phase reports that recorded the project as it happened. Where those sources disagree, both readings are given.

## Eras

### The IndiaLang era (November 2025)

The oldest surviving file in the repository is `tests/test.py`, timestamped 2025-11-05. It is a Python unittest named `IndiaLangTest` that runs `target/release/indialang.exe` against a dozen `examples/*.ind` programs (`basic.ind`, `class.ind`, `import_test.ind`, and others) and checks their exact output. None of those examples survive; every `.ind` file has since been deleted from the repository.

`docs/india-lang-legacy.md`, consolidated from the old `IndiaLang_Documentation.md`, records what the language was: a JavaScript-flavored language with `let`, arrow functions, classes instantiated with `new`, promises, async/await, and optional type annotations that the parser accepted even when wrong ("Type error (but still parseable)"). The test harness also shows the implementation was in Rust from the start, since `target/release/indialang.exe` is a Cargo-style release binary.

Two more artifacts from the end of that month: `als-vscode/tsconfig.json` (2025-11-28), so a VS Code extension was configured in the project's first weeks, and `tests/diagnostics.rs` (2025-11-28), the oldest Rust file in the repo, which today holds only a placeholder test.

### Naming in flux, core taking shape (2025-11-28 to 2025-12-12)

Between the IndiaLang evidence of November 5, 2025 and the first AdeshLang-branded changelog of December 12, 2025, the project appears to have been called MyLang. The traces are scattered but consistent. `docs/ARCHITECTURE_AND_DESIGN.md` contains a "MyLang Architecture Refactoring Guide" and a "NaN-Boxing Design Document for MyLang" whose profiling example invokes `./target/release/mylang test.adesh`. A build badge preserved in the consolidated old Readme (`docs/CHANGELOG_AND_META.md`) still links to `github.com/ajaytainwala-dev/mylang`, and the migration comment in `.github/workflows/ci.yml` describes the old origin as `ajaytainwala-dev/mylang`. Notably, that MyLang-era valgrind command already runs a `.adesh` file: the extension changed before the final name did (`otherLangs/math.adesh` is timestamped 2025-12-10).

The Rust core also took shape in this window. `src/utils/collections.rs` (2025-12-02) is the oldest surviving file under `src/`, and the same day produced the original integration suites `tests/borrow/mod.rs`, `tests/jit/mod.rs`, `tests/memory/mod.rs`, and `tests/regressions/mod.rs`. Borrow checking, JIT, and memory testing were concerns from the start, not late additions.

### The type system era (2025-12-12 to 2026-01-06)

AdeshLang v0.2.0, the "Type System Enhancement Release", is dated December 12, 2025 in the changelog section of `docs/CHANGELOG_AND_META.md` (a January 2026 status dashboard instead cites the release as December 19, 2025). It turned the language statically typed: Hindley-Milner style inference, explicit annotations, generics with bounds, traits, pattern matching with exhaustiveness checking, ownership and borrowing, `Option<T>` and `Result<T, E>`, enums, and structs. The same document notes the version moved up from v0.1.0, which is the only surviving reference to the first version number.

Work logged for December 30, 2025 to January 1, 2026 (`docs/PHASE_AND_STATUS_REPORTS.md`, section from `COMPLETION_STATUS_JAN2026.md`) fixed more than 25 clippy warnings across the codebase, and the January 1, 2026 status dashboard marks memory safety "100% Complete" and the JIT backend "Fully Working" as of December 30, 2025.

Then came the release the docs call v1.0: "AdeshLang v1.0 - Compile-Time Memory Safety Release", dated January 6, 2026 in the section of `docs/CHANGELOG_AND_META.md` consolidated from `RELEASE_NOTES_v1.0.md`. It announced Rust-equivalent memory safety through compile-time validation: ownership tracking, borrowing with non-lexical lifetimes, Send/Sync checking, and zero runtime overhead across all backends. The package version, however, stayed at 0.x. A note added January 14, 2026 to the same reports reads "This is a v0.2.0 milestone snapshot; the crate version is now v0.3.0", and `docs/status-and-roadmap.md` records the drift between the docs' version labels and `Cargo.toml`. The machinery this era produced is still in place: `src/parsing/cfg_borrow/` carries files timestamped 2026-01-02, the same date as the negative test programs in `tests/memory_safety/` (`use_after_move.adesh`, `double_free.adesh`, `free_while_borrowed.adesh`, `borrow_conflict.adesh`).

### Backend expansion (2026-01-17 to 2026-02-23)

The compiler's backend directories date in sequence: `src/backends/wasm/` from 2026-01-17, `src/backends/jit/` from 2026-01-21, and `src/backends/aot/` plus `src/backends/common/` from 2026-01-23. The type system grew in the same days: `src/typesystem/type_info.rs` (2026-01-21), `src/typesystem/layouts/` and `src/typesystem/vtable/` (2026-01-23), and `src/parsing/variance.rs` (2026-01-23), whose doc comment still opens with "Variance Analysis (Phase 3)".

February 2026 closed the loop. A session summary dated February 15, 2026 ("All pending features implemented") and a February 16, 2026 update to the release notes, both preserved in `docs/CHANGELOG_AND_META.md` and `docs/PHASE_AND_STATUS_REPORTS.md`, mark the point where the project reported all backends consistent, 476/476 library tests passing, and zero compiler warnings. The v0.3.0 footer in the changelog reads "Release Date: February 2026" for the cryptography release (`import Crypto`, Argon2id, AEAD ciphers, Ed25519, Merkle trees). The GPU backend is documented in `docs/gpu/gpu-implementation.md` with session dates of February 17 and February 23, 2026, and the package manager's reference `docs/ECOSYSTEM_AND_ADL.md` is dated February 17, 2026.

### The tooling and ecosystem era (2026-04-03 to 2026-09-14)

After the language stabilized, the repository filled out with tools, each with its own first timestamp:

- `docs-website/index.ts` from 2026-04-03 (the Docusaurus site).
- `als/README.md` and `als/ALS_UPDATE_VALIDATION.md` from 2026-06-24. The latter records the language server tracking "CFG v2.1/v2.2 + ARC" syntax (`share`, `strong`, `weak`). ALS had been planned as "Phase 9" of a numbered development plan whose phases 1-8 the phase reports mark complete.
- `installer/` sources from 2026-08-01.
- `benches/` real Criterion benchmarks from 2026-08-10, replacing placeholder benchmarks (per the August 2026 changelog entry).
- `web_editor/` from 2026-08-12.
- `src/backends/llvm/`, `src/backends/lowering/`, `src/backends/mlir/`, and `tests/backend_semantic_equivalence.rs` from 2026-08-16.
- `mcp/adesh_mcp/` from 2026-09-03.
- `editor/`, the ratatui TUI, from 2026-09-05.
- `ai/` model pipeline from 2026-09-07.
- `mobile/`, the Flutter app plus Rust bridge, from 2026-09-09.
- `crates/adesh-wasm` from 2026-09-14.

### Consolidation and hardening (August 2026)

Two things happened in August 2026. First, a hardening pass recorded in the changelog as "v0.3.1 - Memory Safety & Performance Hardening (August 2026)": 12 memory-safety gaps fixed (interprocedural lifetime analysis, Send/Sync promoted to errors, RAII drop-order fixes, while-loop borrow analysis), redundant ARC manager locking removed, placeholder benchmarks replaced with real measurements, VIR validation implemented where it had been a no-op, and a dead `ir/passes/` directory deleted.

Second, on 2026-08-29 the sprawling root-level markdown history was consolidated: `docs/CHANGELOG_AND_META.md` absorbed 13 files (changelogs, release notes, TODO, security and third-party notices), `docs/PHASE_AND_STATUS_REPORTS.md` absorbed 71 phase and status reports, and `docs/india-lang-legacy.md` preserved the single IndiaLang-era document. The original files no longer exist; each consolidated file's header records the merge.

### Migration and release (2026-09-14 to 2026-09-15)

The visible history begins here. "Initial Commit" and "Refactor and clean up code across multiple modules" (by ajaytainwala-dev) are dated 2026-09-14, followed by three commits from google-labs-jules[bot] fixing Clippy errors, deprecations, and CI test failures. Pull request #1, "Fix Clippy warnings, Ratatui deprecations, and test failures", was merged on 2026-09-15 from the branch `jules-fix-ci-clippy-errors-8939469206918005176`, the only pull request in the squashed history. The final commit, also 2026-09-15, is "Update license badge to version 0.3.0", which is where the repository stands: v0.3.0 in `Cargo.toml`, under the custom "AdeshLang License v2.0" (`LICENSE`, Copyright (c) 2025-2026 Ajay Tainwala).

The CI workflow written at this time carries a comment: "Repository migration: origin is currently ajaytainwala-dev/mylang; keep the official destination in one overridable workflow-level variable", with `ADESH_REPO: adeshlang/adeshlang`. The local remote now points at `https://github.com/adeshlang/adeshlang.git`, so the migration the comment anticipated has happened, and the comment survives as the only in-tree record of the old repository name. See [Migration context](background--migration-context) for the move itself.

## Longest-standing features

These files are the oldest in the repository and are still in use, in roughly chronological order:

- `tests/test.py` (2025-11-05): the IndiaLang test harness, kept even though every program it references is gone.
- `tests/diagnostics.rs` (2025-11-28): oldest Rust file in the repo, still compiled as a placeholder test.
- `als-vscode/tsconfig.json` (2025-11-28): the VS Code extension predates almost every other tool in the repo.
- `src/utils/collections.rs` (2025-12-02): FxHash-backed map and set wrappers, still exported through `src/utils/mod.rs`.
- `tests/borrow/mod.rs`, `tests/jit/mod.rs`, `tests/memory/mod.rs`, `tests/regressions/mod.rs` (2025-12-02): the four original integration suites.
- `src/parsing/cfg_borrow/` (2026-01-02): the CFG borrow analysis that anchors the compile-time memory safety passes.
- `src/typesystem/type_info.rs` (2026-01-21) and `src/parsing/variance.rs` (2026-01-23): still compiled in, with `src/parsing/mod.rs` declaring `pub mod variance`.

For comparison, the oldest files in `examples/` date to 2026-03-04, so the current example corpus is months younger than the compiler that runs it.

## Deprecated features

- The `.ind` extension and the IndiaLang identity: every `.ind` file has been removed, `indialang.exe` is gone, and the legacy language doc survives only as `docs/india-lang-legacy.md`. The binary was later `mylang`, and is now `adesh` (`Cargo.toml`).
- `init` and `this` constructor syntax: the legacy doc records that `constructor` and `self` were introduced as the preferred forms, with old syntax kept working at the time for backward compatibility. The old forms belong to the pre-v0.2.0 language.
- `ir/passes/`: removed in the August 2026 hardening pass as a dead duplicate of `src/parsing/hir_passes.rs` and `src/parsing/ast_optimizer.rs`, unreferenced by any module.
- The root-level markdown records (`CHANGELOG.md`, `CHANGELOG_v0.2.md`, `RELEASE_NOTES_v1.0.md`, `TODO.md`, and the rest): consolidated into `docs/CHANGELOG_AND_META.md` and its siblings on 2026-08-29. The originals no longer exist as separate files.

## Major rewrites

- The language itself, which is the largest rewrite in the repo's history. The IndiaLang of November 2025 was a dynamically typed, JavaScript-like language where type annotations were optional and advisory. The v0.2.0 release of December 12, 2025 made the language statically typed with ownership and borrowing, and the "v1.0" compile-time memory safety release of January 6, 2026 added Rust-equivalent guarantees with zero runtime overhead. The implementation language, Rust, did not change across this rewrite; what changed was the language being implemented.
- The unified runtime ABI refactoring, documented in `docs/PHASE_AND_STATUS_REPORTS.md` as the "MyLang Refactoring - Complete Implementation Summary". Ten commits folded duplicated arithmetic and comparison logic out of the interpreter, VM v1 and v2, and the bytecode interpreter (about 240 lines removed), while JIT and AOT kept their type-specialized code generation on the stated reasoning that calling the ABI at runtime would negate their performance. Semantic equivalence across backends is now guarded by `tests/backend_semantic_equivalence.rs`.
- The NaN-boxing migration. A design document addressed to MyLang (`docs/ARCHITECTURE_AND_DESIGN.md`) proposed shrinking the runtime `Value` from about 40 bytes to 8 bytes by storing values in NaN bit patterns of a float; a weekly log preserved in `docs/CHANGELOG_AND_META.md` records the first implementation at 517 lines. Today it is `src/runtime/nanvalue.rs`, 2095 lines.
- The docs consolidation of 2026-08-29, which merged 85 root-level documents into three consolidated files under `docs/`.
- The history squash of 2026-09-14, which reduced the project's entire past to "Initial Commit" plus six cleanup commits. This is why the timeline above rests on file timestamps and docs rather than `git log`.

## Growth trajectory

The repo grew in a consistent order: compiler first, backends second, tooling third, ecosystem last.

1. Compiler core (November to December 2025): interpreter, tests, and a VS Code extension config by 2025-11-28; Rust core files and the four integration suites by 2025-12-02; first typed release v0.2.0 on 2025-12-12.
2. Backends and safety (December 2025 to February 2026): memory safety complete 2025-12-30, compile-time safety announced 2026-01-06, wasm 2026-01-17, JIT 2026-01-21, AOT 2026-01-23, GPU/MLIR documented February 2026. This era took the project from a handful of execution paths to the 11 backends declared in `src/toolchain/config/mod.rs`.
3. Tooling (April to September 2026): docs site 2026-04-03, language server June 2026, installer and benchmarks August 2026, web editor, MCP server, TUI editor, AI model, and mobile app August to September 2026.
4. Ecosystem: the `adl` package manager documented 2026-02-17, the WASM binding crate `crates/adesh-wasm` on 2026-09-14.

Versions moved from v0.1.0 (known only from the v0.2.0 changelog's "updated from v0.1.0") to v0.2.0 on 2025-12-12, to v0.3.0 in the crate by 2026-01-14 with release notes updated 2026-02-16. The "v1.0" label in `RELEASE_NOTES_v1.0.md` was the docs' name for the January 6, 2026 memory safety milestone; the crate never left 0.x, and the last commit of 2026-09-15 updates the license badge to v0.3.0. `docs/status-and-roadmap.md` acknowledges this docs drift.

For the current shape of the project, see the [overview](overview); for scale, see [By the numbers](by-the-numbers). The reasoning behind the era-spanning decisions (zero-GC memory safety, backend parity, the bundled toolchain) is collected in [Design decisions](background--design-decisions).
