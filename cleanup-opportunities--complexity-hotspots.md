# Complexity hotspots

Measured file sizes and line counts across `src/`, `als/src/`, `editor/src/`, and `crates/` (726 `.rs` files total), plus the biggest `.adesh` sources and the shape of the `src/` tree. These are observations about where the code accreted, not a call to restructure anything this week.

## Top 10 Rust files by line count

Line counts were measured with PowerShell on 2026-09-15; sizes are bytes on disk. The headline is that one file dominates everything else by a factor of four.

| # | File | Lines | Size |
| --- | --- | --- | --- |
| 1 | `src/execution/runtime_core/interpreter_core.rs` | 22,691 | 1,074.8 KB |
| 2 | `src/backends/aot/cranelift_impl/instructions/calls/builtins.rs` | 5,857 | 299.0 KB |
| 3 | `src/backends/jit/native/compiler.rs` | 4,229 | 199.7 KB |
| 4 | `als/src/adl.rs` | 3,190 | 114.0 KB |
| 5 | `src/backends/jit/native/runtime_bridge.rs` | 3,078 | 101.3 KB |
| 6 | `src/semantics/engine.rs` | 3,070 | 103.1 KB |
| 7 | `src/runtime/stdlib_src/collections/collections_builtins.rs` | 2,798 | 101.0 KB |
| 8 | `src/runtime/stdlib_src/http/api.rs` | 2,797 | 104.8 KB |
| 9 | `src/execution/bytecode/bytecode_old.rs` | 2,602 | 102.7 KB |
| 10 | `src/backends/mlir/gpu.rs` | 2,437 | 83.4 KB |

### What each one is, and where a split would land

- `src/execution/runtime_core/interpreter_core.rs` is the interpreter's core: environments, function calls, expression and statement evaluation. It grew because the interpreter is the reference execution path where every language feature lands first. A split is already underway: `src/execution/runtime_core/exec/` exists, and `src/execution/runtime_core/exec/helpers.rs:9` still reads "TODO: Extract remaining helper methods from exec.rs (~1000 lines)". Continuing that extraction, grouped by evaluation domain, is the natural next step, and someone already bookmarked it.
- `src/backends/aot/cranelift_impl/instructions/calls/builtins.rs` is one large dispatch over `CallBuiltin` instructions: array methods, I/O, the full integer and float conversion ladder, and object operations. Each arm is small; there are just many of them. Splitting by builtin family, mirroring the namespaces in `src/runtime/stdlib_src/`, would keep the dispatcher thin.
- `src/backends/jit/native/compiler.rs` is the native JIT compiler built on cranelift-jit. Lowering, module setup, and emission evolved together around the cranelift API, so the file absorbed all three. Separating variable and value mapping from per-instruction lowering would let tests target each half.
- `als/src/adl.rs` implements the language server's `.adl` support: completion, hover, diagnostics, code actions, formatting, semantic tokens, document links, and selection ranges for `adesh.adl` and `adesh.lock.adl` files. Its header describes it as the ADL equivalent of the JavaScript `package.json` editing experience. Each LSP feature is individually small; a per-feature split is mechanical work.
- `src/backends/jit/native/runtime_bridge.rs` holds the C-callable functions that let JIT-compiled code reach back into the Rust runtime for composite values (arrays, objects, printing). It grew with every value type the JIT needed to touch; splitting by value category would make the FFI surface easier to review.
- `src/semantics/engine.rs` is the semantic analysis index shared by the compiler and the language server, per its header. Shared infrastructure accretes because both consumers push features into it. A split along analysis kinds (name resolution, typing, symbol tables) would match how it is consumed.
- `src/runtime/stdlib_src/collections/collections_builtins.rs` binds the Collections namespace: 15 collection types with their method surfaces. One file because the registry pattern is uniform; a per-type split would mirror the layout the HTTP stdlib already uses.
- `src/runtime/stdlib_src/http/api.rs` is the fan-in point for the HTTP stdlib, which spreads across 34 sibling modules declared in `src/runtime/stdlib_src/http/mod.rs` (`http1/`, `http2/`, `http3/`, `client/`, `server/`, `proxy/`, `websocket/`, plus headers, digests, middleware, budgets, and more). `api.rs` registers and wraps all of them into the builtin object graph; splitting the registration per sub-namespace would shrink it without moving logic.
- `src/execution/bytecode/bytecode_old.rs` implements the v1 stack and v2 register bytecode compilers, described in its own header as "designed for educational clarity". Despite the name, it is the bytecode module; see [Dead ends](cleanup-opportunities--dead-ends). The v1 and v2 designs are already separable, so one file per version would match the VM's own split (`src/execution/vm/v1_stack.rs` and `v2_register.rs`).
- `src/backends/mlir/gpu.rs` emits GPU kernels for the MLIR path. `src/backends/mlir/gpu.rs:1485` still marks "TODO Phase 4.1: Emit actual kernel body from VIR blocks", so parts are scaffolding; the file grew ahead of the feature. Landing Phase 4.1 may naturally redistribute its weight.

## The frequently cited files, measured

Several files get named whenever size comes up. Measured, they all sit below the top 10 (same 2026-09-15 measurement):

- `src/parsing/hir_passes.rs`: 2,220 lines, 75.6 KB
- `src/execution/vm/v2_register.rs`: 2,199 lines, 102.7 KB
- `editor/src/input.rs`: 2,159 lines, 80.5 KB
- `src/backends/wasm/compiler.rs`: 2,126 lines, 84.8 KB
- `src/ir/mir/lower.rs`: 2,105 lines, 77.6 KB
- `src/runtime/nanvalue.rs`: 2,094 lines, 70.7 KB
- `src/parsing/ast.rs`: 2,085 lines, 71.3 KB
- `editor/src/ui.rs`: 2,061 lines, 69.9 KB
- `src/main.rs`: 1,465 lines, 58.3 KB; modest because the CLI surface lives in `src/toolchain/cli/args.rs` (1,492 lines)

## Biggest .adesh files

There are 1,060 `.adesh` files in the tracked areas of the repo. The largest by far are stdlib sources, and the size ranking itself surfaces the duplication noted in [Dead ends](cleanup-opportunities--dead-ends):

| File | Size | Note |
| --- | --- | --- |
| `src/stdlib/Time.adesh` | 52.7 KB | Duplicated byte-for-byte in `installer/windows/msi/staging/windows-x86_64/std/` |
| `examples/Libraries/atp/atp_production.adesh` | 30.1 KB | |
| `src/stdlib/IO.adesh` | 29.4 KB | Same installer staging duplication |
| `examples/Libraries/http/all_in_one_server2.adesh` | 26.7 KB | The name reads like a second draft of the file below |
| `examples/Libraries/http/all_in_one_server.adesh` | 24.2 KB | |

Everything else in the corpus is under 22 KB; these five are the tail.

## Where src/ keeps its weight

Average `.rs` file size per top-level directory of `src/`. The whole tree holds 690 files and about 9.7 MB of Rust.

| Directory | Files | Average | Total |
| --- | --- | --- | --- |
| `src/semantics/` | 2 | 52.3 KB | 105 KB |
| `src/execution/` | 80 | 25.5 KB | 2,043 KB |
| `src/backends/` | 133 | 21.0 KB | 2,788 KB |
| `src/parsing/` | 55 | 19.5 KB | 1,072 KB |
| `src/ecosystem/` | 8 | 18.0 KB | 144 KB |
| `src/typesystem/` | 21 | 15.6 KB | 328 KB |
| `src/utils/` | 4 | 13.6 KB | 55 KB |
| `src/toolchain/` | 21 | 12.9 KB | 272 KB |
| `src/memory/` | 10 | 12.3 KB | 123 KB |
| `src/testing/` | 3 | 10.9 KB | 33 KB |
| `src/runtime/` | 250 | 9.5 KB | 2,385 KB |
| `src/ir/` | 35 | 9.1 KB | 320 KB |
| `src/cli/` | 16 | 9.0 KB | 144 KB |
| `src/update/` | 7 | 5.8 KB | 41 KB |

The rest are small: `src/tests/` (5 files), `src/stdlib/` (37 Rust files averaging 2.8 KB, the thin Rust side of a stdlib that lives mostly in `.adesh`), a single-file `src/frontend/`, `src/bin/`, the `src/types/` re-export stub, and the empty `src/core/`. The interesting asymmetry: `src/runtime/` has the most files (250) but a modest average, while `src/execution/` and `src/backends/` hold the giants.

## Nesting depth

The deepest path under `src/` is `src/backends/aot/cranelift_impl/instructions/calls/` at five levels, matching the second-largest file in the tree. `src/runtime/stdlib_src/http/` reaches four levels with its 34 sibling modules. Nothing here is pathological; the depth tracks real subsystem structure rather than accidental sprawl.

For the aggregate numbers behind this page, see [By the numbers](by-the-numbers). The gentle summary: no file here is broken, and most of this list will only matter the next time someone touches these files anyway; `interpreter_core.rs` is the one where finishing an already-started split would change daily life.
