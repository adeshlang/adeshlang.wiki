# Todos and fixmes

The Rust tree is unusually clean: a case-insensitive scan for TODO, FIXME, HACK, and XXX across `src/`, `als/src/`, `editor/src/`, and `crates/` returns 20 raw hits, of which 16 are real markers. There are zero FIXME and zero HACK comments in 726 files, and neither `editor/` nor `als/` contains a single marker. The project keeps its debt in `docs/status-and-roadmap.md` and in phase-labeled comments, not in a scattered TODO pile. A low count is a finding, not a disappointment.

## The counts

Measured 2026-09-15 with `rg -n -i "TODO|FIXME|HACK|XXX"`:

| Scope | Raw matches | Real markers |
| --- | --- | --- |
| Rust (`src/`, `als/src/`, `editor/src/`, `crates/`) | 20 | 16 |
| `.adesh` examples | 8 | 1 |
| First-party Python (`ai/`, `mcp/`) | 0 | 0 |

The noise, for the record: date-format placeholders at `src/runtime/stdlib_src/system/time.rs:383` and `src/backends/common/builtins/datetime.rs:453` (both `.replace("XXX", "%:z")`), a UUID format example at `src/runtime/stdlib_src/random/strings.rs:74`, and a naming note at `src/lib.rs:53` (`from_xxx naming is intentional`). The Python picture needs one caveat: 107 markers exist under `ai/`, but all of them are inside the vendored, gitignored `ai/llama_cpp_repo/` copy of the llama.cpp server, which is upstream code, not first-party debt. Of the `.adesh` hits, seven are the literal word "Todo" used as a task-state value in examples (`examples/real_world/01_task_manager.adesh:77`, `examples/extend/05_enum_extend.adesh:241`); the one real marker is `examples/oop/comprehensive_oop_test.adesh:177`: "Static Methods (TODO: Needs verification)".

## Clusters

The 16 real markers group into three areas:

- `src/execution/` (7): six around the interpreter core and its `exec/` split, one in the v1 stack VM.
- `src/backends/` (6): three in MLIR, two in JIT tiering and adaptation, one in the ML helper module.
- `src/parsing/` (3): two inheritance checks in `ast.rs`, one decorator emit phase.

## The interesting markers, quoted

1. `src/execution/runtime_core/interpreter_core.rs:18256`: "**ARCHITECTURAL ISSUE (Phase 3 TODO)**: This function creates a brand NEW `Exec` instance for each call, which is inefficient: Allocates new Vec<Env> for every call... Causes O(n*m) complexity for map/filter/reduce... Can cause stack overflow for nested operations." The comment then names the fix: "BETTER ALTERNATIVE: Use `Interpreter::call_user_function()`". A known bottleneck with a named remedy is the most actionable marker in the tree.
2. `src/execution/runtime_core/exec/helpers.rs:9`: "TODO: Extract remaining helper methods from exec.rs (~1000 lines)". The interpreter split described in [Complexity hotspots](cleanup-opportunities--complexity-hotspots) is in progress; this is its bookmark.
3. `src/parsing/decorator_pipeline.rs:132`: "TODO: Implement emit phase execution in JIT/AOT/VM/WASM backends". The widest single gap: decorators flow through the pipeline but no backend executes the emit phase yet.
4. `src/backends/mlir/gpu.rs:1485`: "TODO Phase 4.1: Emit actual kernel body from VIR blocks". GPU kernels are scaffolding until this lands.
5. `src/backends/common/ml/mod.rs:1438`: "TODO: Actually lower to MLIR and optimize".
6. `src/backends/mlir/mod.rs:159`: "TODO: Replace with actual MLIR module type" (the module is currently held as a `String`).
7. `src/backends/mlir/lowering.rs:732`: "TODO: Implement symbol table lookup from VIR metadata" (sits on `let is_direct_call = false;`).
8. `src/parsing/ast.rs:1359` and `src/parsing/ast.rs:1366`: "TODO: Implement proper inheritance checking" and "TODO: Calculate actual depth in inheritance hierarchy". These read like a known gap rather than a forgotten note; whether newer passes (the unified safety pass, cfg_borrow) already cover part of this is worth checking before touching them.
9. `src/execution/vm/v1_stack.rs:544`: "TODO: Full implementation would:" (the intended list continues in the comment).
10. `src/backends/jit/adaptive/mod.rs:719`: "TODO: Implement module loading".

Three more are performance twins: `src/execution/runtime_core/exec/iterative_eval.rs:190` ("Implement iterative call evaluation") and `src/execution/runtime_core/exec/expression_eval/calls.rs:808` plus `builtin_methods.rs:577` and `:604`, all repeating "PERFORMANCE NOTE (Phase 3 TODO): Same optimization needed as map()".

## Stale-looking markers

None look abandoned so much as paused. The Phase 3 and Phase 4.1 labels tie the comments to a plan documented elsewhere, which is the opposite of stale. The two candidates worth a freshness check are the `ast.rs` inheritance pair, which has no phase label, and `src/backends/jit/tiered/mod.rs:1804` ("proper exception throwing is a TODO"), which lives in a test and describes a limitation rather than queued work.

## The curated roadmap

`docs/status-and-roadmap.md` (consolidated from four status documents on 2026-08-29) is the intended home for open work, and it is more informative than the inline markers:

- Known gaps, at `docs/status-and-roadmap.md:115`: interpreter method-call parity with the backends, bytecode VM feature parity across both VM versions, tightening the end-to-end "ship a wasm artifact" path, and docs drift, which the doc states plainly: "many top-level docs reference v0.2.x while Cargo.toml is v0.3.0".
- Next focus, in recommended order, at `docs/status-and-roadmap.md:125`: backend parity on the core language surface, then documentation hygiene with a single source of truth, then stronger safety and diagnostics UX.
- Planned for v0.3, a checklist at `docs/status-and-roadmap.md:577`: advanced trait features, associated types, complex lifetime management, more type-annotated stdlib functions, IDE integration improvements, and interactive type debugging.

That document also demonstrates its own second priority: its module map still points readers at `src/types/typechecker.rs` and sibling files, while `src/types/` now contains only the 196-byte re-export stub and the type system lives in `src/typesystem/` (see [Dead ends](cleanup-opportunities--dead-ends)). The drift the roadmap warns about is already in the roadmap.

The honest summary: 16 markers across roughly 726 files is a low count, and they cluster around two deliberate efforts, the interpreter split and MLIR/GPU phases. Anyone picking up work should start from the roadmap's next-focus list, then use these markers as the file-level detail underneath it.
