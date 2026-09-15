# Cleanup opportunities

This section is an inventory of known maintenance debt, verified on disk during the 2026-09-15 wiki regeneration. Everything here was checked with real commands (directory listings, `git ls-files`, ripgrep, line counting) rather than assumed, and the tone is factual: these are nudges, not alarms.

One caveat for archaeology: the git history is squashed. The repository arrived as a single "Initial Commit" (e9296b2) on 2026-09-14 that imported 2,283 files and 576,343 lines, followed by only seven more commits. `git blame` therefore tells you almost nothing; file modification dates and cross-references between modules are the tools for figuring out whether something is a leftover or a live feature.

- [Dead ends](cleanup-opportunities--dead-ends): empty directories, stub modules, stale tracked files, and which suspicious directories turn out to be properly ignored local clutter.
- [Complexity hotspots](cleanup-opportunities--complexity-hotspots): measured line counts and file sizes, starting with the 22,691-line `src/execution/runtime_core/interpreter_core.rs`.
- [Todos and fixmes](cleanup-opportunities--todos-and-fixmes): all 16 inline TODO markers in the Rust tree, the clusters they form, and the curated roadmap in `docs/status-and-roadmap.md`.

For the scale numbers behind these pages, see [By the numbers](by-the-numbers).
