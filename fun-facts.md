# Fun facts

AdeshLang's repository keeps its whole past on disk: a Python test suite for a binary named `indialang.exe`, design documents addressed to "MyLang", and a 71 KB file whose only job is to shrink runtime values into the NaN patterns of a float. Each fact below can be checked against the files named in it. For the full history, see [Lore](lore).

## Three names in one year

The language was IndiaLang in November 2025: `tests/test.py` (dated 2025-11-05) runs `target/release/indialang.exe` on `.ind` example files. It appears to have been MyLang for a while after that: `docs/ARCHITECTURE_AND_DESIGN.md` carries a "NaN-Boxing Design Document for MyLang" whose profiling example runs `./target/release/mylang test.adesh`. By December 12, 2025 the v0.2.0 changelog is titled "AdeshLang v0.2.0". The GitHub repository followed the same path: the migration comment in `.github/workflows/ci.yml` names the old origin as `ajaytainwala-dev/mylang`, and the project now lives at `adeshlang/adeshlang`. The old phase reports repeatedly promise code that is "future-proof for language rename", and it was indeed renamed, twice.

The meaning of "Adesh" is never stated in the repo. In Hindi and Sanskrit the word आदेश (adesh) means command or instruction, which would suit a language that compiles to machine code, but that reading is a guess. The only in-tree authorship mark is the signature in `src/main.rs`: `@author: Ajay Tainwala`.

## 2095 lines to make a value 8 bytes

`src/runtime/nanvalue.rs` is about 71 KB, and its header states the purpose in one line: "reducing the Value size from ~40 bytes to 8 bytes". The trick is NaN-boxing: integers, typed scalars, and 48-bit object handles are packed into the quiet-NaN bit patterns of an IEEE 754 double, so a dynamic value is exactly one machine word. The file carries a surprising amount of engineering on top of that, including a 16-bit generation counter on every object handle to defeat ABA problems after slot recycling, and lock-free compare-and-swap reference counting. The design document behind it (in `docs/ARCHITECTURE_AND_DESIGN.md`, still addressed to MyLang) predicted 30-50% faster execution and 40% less memory, and a weekly log preserved in `docs/CHANGELOG_AND_META.md` records the first implementation at 517 lines. It has roughly quadrupled since.

## The benchmark scratchpad

`otherLangs/` is a private comparison folder that was never cleaned up: fib and factorial programs in JavaScript, Python, and C++ dated 2025-11-16 to 2025-11-28 (`otherLangs/fib.js`, `otherLangs/fib.py`, `otherLangs/fib.cpp`), a perf trio from 2026-01-28 (`otherLangs/perf.py`, `otherLangs/perf.cpp`, `otherLangs/perf.js`), and one stray `otherLangs/math.adesh` from 2025-12-10. It reads as the author timing AdeshLang against the languages it borrows ideas from. The habit later became official infrastructure: the August 2026 changelog entry records placeholder Criterion benchmarks being replaced with real measurements in `benches/`.

## A 5 MB binary the repo politely ignores

`test.out` sits in the repository root: a 5.05 MB executable timestamped 2026-09-15, the same day as the final v0.3.0 release commit. It was never committed. `git log --all -- test.out` is empty, and `.gitignore` carries a dedicated `test.out` line, so the release working tree shipped with a compiled test binary sitting next to the Readme, deliberately ignored rather than deleted.

## An AI that knows one language and nothing else

`ai/README.md` says the bundled model "intentionally excludes general-world knowledge to remain compact, fast, and local consumer hardware friendly". Its entire world is AdeshLang: syntax, semantics, stdlib, CLI, and compiler internals, nothing else. `docs/RELEASE.md` serves it under the name `adeshlang/adesh-coder-0.5b`, a 0.5-billion-parameter model scoped to a language that, at the time it was trained, had existed for under a year.

## Small print

- The oldest Rust file in the repo, `tests/diagnostics.rs` (2025-11-28), is a placeholder test that asserts `1 == 1`, kept "to satisfy cargo test in this binary crate".
- `src/parsing/variance.rs` opens with the words "Variance Analysis (Phase 3)", so the numbered phase plan from the 2026 status reports survives inside a code comment.
- A case-insensitive search for TODO, FIXME, and HACK across `src/`, `als/src`, and `editor/src` returns 16 matches, all of them in the compiler. The language server and the TUI editor contain none.
- `docs/cli-guide.md` tells Windows users to alias `target/release/adeshland.exe`; the binary is actually `adesh.exe`.

See [By the numbers](by-the-numbers) for a quantitative view of the same codebase, [Migration context](background--migration-context) for how the repository moved from `ajaytainwala-dev/mylang` to `adeshlang/adeshlang`, and the [overview](overview) for what the project ships today.
