# Background

Why the AdeshLang codebase looks the way it does: the reasoning behind its major design decisions, the traps that most often catch contributors, and the identity changes the project went through (a language rename, a repository move, a docs consolidation, and a history squash). For the timeline of when these things happened, see [Lore](lore); this section is the technical why.

## Pages in this section

- [Design decisions](background--design-decisions): zero-GC safety, first-class ARC, eleven backends with semantic parity, the IR ladder, Cranelift/MLIR/wasmtime, the pinned toolchain, the layered stdlib, and lint policy, each with the evidence behind it.
- [Pitfalls](background--pitfalls): wasm32 dependency gating, the debug-only GPU backend, what clippy actually enforces, the backend parity suites, examples that double as tests, CI path filters, squashed history, giant single files, and stub modules.
- [Migration context](background--migration-context): IndiaLang to AdeshLang, `ajaytainwala-dev/mylang` to `adeshlang/adeshlang`, docs consolidated on 2026-08-29, history squashed on 2026-09-14, and what each change means for contributors today.

Related reading: [Overview](overview) for the language pitch, [How to contribute](how-to-contribute) for the day-to-day workflow, [Security](security) for the security model.
