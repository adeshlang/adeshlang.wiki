# Migration context

AdeshLang changed its name, its repository home, its documentation layout, and its git history in a short span in 2026. This page records each identity change, cites the in-repo evidence, and notes what it means for contributors today. The [Lore](lore) page tells the same story as a narrative timeline.

## IndiaLang to AdeshLang

The language was once called IndiaLang: source files used the `.ind` extension and the syntax was JavaScript-like. `docs/india-lang-legacy.md` preserves that era, consolidated on 2026-08-29 from `IndiaLang_Documentation.md`. Its examples use `ind` code fences, JS-style constructs (`let a = 10;`, `print("a:", a);`), JSDoc-flavored documentation blocks (`@param {number} x`), and built-in promises and timers. The page's own title has been rebranded to "AdeshLang Programming Language Documentation", so the file reads as a renamed legacy document describing the old surface.

Today the language is the opposite shape: statically typed, `.adesh` files, ownership and borrow checking, a Rust-inspired surface with first-class ARC (`share`/`strong`/`weak`). Two consequences for contributors. First, if you find `ind`, `IndiaLang`, or promise-timer-era syntax in docs, you are reading the legacy layer, and new writing should use the current surface (see [Language surface](features--language-surface)). Second, do not treat `docs/india-lang-legacy.md` as current reference; it is kept for history.

## The repository move to adeshlang/adeshlang

The origin of the repository was `ajaytainwala-dev/mylang`; the official destination is `adeshlang/adeshlang`. The operational trace is a comment in `.github/workflows/ci.yml`:

```yaml
# Repository migration: origin is currently ajaytainwala-dev/mylang; keep the
# official destination in one overridable workflow-level variable.
env:
  ADESH_REPO: adeshlang/adeshlang
```

So the workflow pins the destination once, in an overridable variable, rather than scattering the org name through the pipeline. `Readme.md` already points at the new home: the clone URL and the Build badge link both reference `github.com/adeshlang/adeshlang`, and PR #1 (merged 2026-09-15) came from an `adeshlang/` branch, so the destination org is live.

One caveat worth knowing: several `Readme.md` badges are static shields.io badges (hardcoded "Passing", "Tests Passing (100%)"), not live CI feeds, so they reflect intent rather than pipeline state. What this means today: link and clone `adeshlang/adeshlang`, and if the destination ever moves again, the single switch is `ADESH_REPO` in `.github/workflows/ci.yml`.

## Docs consolidation on 2026-08-29

On 2026-08-29 the root-level markdown files were merged into categorized documents under `docs/`. The header notes state the counts: `docs/CHANGELOG_AND_META.md` was consolidated from 13 markdown files, `docs/ARCHITECTURE_AND_DESIGN.md` from 23, `docs/cfg-design.md` from 4, `docs/status-and-roadmap.md` from 4, and `docs/india-lang-legacy.md` from 1. Each consolidated file marks its sources with `## Source: <original file>` section headers.

What this means today: the old document names no longer exist as files, but they survive as `## Source:` markers inside the consolidated docs. When some old doc name is referenced (in issues, in comments, in this wiki), search inside `docs/` for that `Source:` heading instead of looking for the file. And expect the consolidated files to be large; search, do not read cover to cover.

## History squash on 2026-09-14

The git history was squashed to 7 commits: `e9296b2 Initial Commit` plus fix commits on 2026-09-14, with PR #1 and a badge update on 2026-09-15. Nothing older survives in git.

What this means today: `git blame` tells you which of seven commits touched a line, which is nearly useless for archaeology. The reliable substitutes are the docs themselves (with their `## Source:` markers and internal dates), the legacy documentation, and file contents. See [Pitfalls](background--pitfalls) for how to work without history.

## The old wiki, regenerated 2026-09-15

The previous wiki snapshot lives in `overview/` at the repo root: `overview/architecture.md`, `overview/getting-started.md`, and `overview/glossary.md`, with file timestamps of 2026-09-15. The deeper wiki you are reading now (in `droid-wiki/`) takes over from that three-page snapshot, which remains useful as a compact summary (the glossary's one-line definitions in particular).

## What this adds up to for contributors

- Use current names everywhere: AdeshLang, `.adesh`, `adeshlang/adeshlang`. IndiaLang, `.ind`, and `ajaytainwala-dev/mylang` are historical references only.
- The single overridable destination is `ADESH_REPO` in `.github/workflows/ci.yml`.
- For how and why questions older than 2026-09-14, consult `docs/` (search the `## Source:` markers) rather than git history.
- Docs-only pull requests do not trigger CI (see [Pitfalls](background--pitfalls)), so documentation edits land without build validation; check your links by hand.
- For the timeline version of all of this, read [Lore](lore).
