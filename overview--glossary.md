# Glossary

Terms used across AdeshLang documentation, code, and this wiki. When a term names a module, the backticked path is where the implementation lives.

## Language and compiler

| Term | Meaning |
| ---- | ------- |
| AdeshLang (Adesh) | The language implemented by this repository. "Adesh" is also the CLI command name. The project was earlier called IndiaLang (`.ind` files), then MyLang, before settling on AdeshLang. |
| `.adesh` | Source file extension for AdeshLang programs. |
| AST | Abstract syntax tree produced by the parser (`src/parsing/ast.rs`). |
| HIR | High-level IR; the AST lowered into analyzable form (`src/parsing/hir.rs`, lowered by `src/parsing/hir_lower.rs`). Safety passes run on/around HIR. |
| MIR | Memory IR; ownership/borrow-annotated intermediate form (`src/ir/mir/`). Also the name of LLVM's own IR, so context matters. |
| VIR | Value IR; the normal entry representation for backends (`src/ir/vir/`). |
| LIR | Low-level IR; typed, SSA-style form consumed by JIT/AOT (`src/backends/common/lir/`). |
| MLIR | Multi-Level IR from LLVM; the substrate for the GPU backend (`src/backends/mlir/`). |
| SSA | Static single assignment; the form LIR uses so backends can optimize and compile directly. |
| Semantic parity | The guarantee that all eleven backends produce identical program behavior. |
| Zero-GC | No garbage collector; memory is managed by ownership, RAII, and deterministic drop. |
| ARC | Automatic reference counting; first-class in the language via `share`, `strong`, and `weak` (`src/memory/arc/`, `src/runtime/arc.rs`). |
| Ownership / borrowing | Compile-time rules that make each value have one owner and controlled borrows; enforced by `src/parsing/ownership.rs`, `src/parsing/borrow_check.rs`, and related passes. |
| Drop insertion | Compiler pass that places deterministic deallocations (`src/parsing/drop_insertion.rs`). |
| Escape analysis | Pass proving which values stay local (`src/parsing/escape_analysis.rs`). |
| Deferred execution (`defer`) | Language feature scheduling cleanup at scope exit; see the defer guide at `docs/defer-guide.md`. |
| Decorator | `@`-prefixed annotation processed at compile time (`src/parsing/decorator_pipeline.rs`, `docs/decorators-guide.md`). |
| Sum types | `Option<T>` and `Result<T, E>` style enums in the language (`docs/type-system-guide.md`). |
| Flow-sensitive inference / narrowing | Type inference that refines types along branch conditions (implemented in `als/src/analysis.rs` and the type checker). |
| NaN-boxing | Packing small values into the payload bits of a NaN double so no heap allocation is needed (`src/runtime/nanvalue.rs`). |

## Backends

| Term | Meaning |
| ---- | ------- |
| Backend | One of eleven execution targets; enumerated by `ExecutionBackend` in `src/toolchain/config/mod.rs`. |
| NJIT (Native JIT) | Cranelift-based JIT that emits machine code; the headline fast backend (`src/backends/jit/native/`). |
| Adaptive JIT | JIT that speculates and deoptimizes when speculation fails (`src/backends/jit/adaptive/`). |
| Tiered JIT | Interpreter-first execution with promotion to compiled code by hotness (`src/backends/jit/tiered/`). |
| Mixed mode | JIT first with interpreter fallback (`ExecutionBackend::Mixed`). |
| Safe mode | Interpreter-only execution with all checks on, no JIT (`ExecutionBackend::Safe`). |
| AOT | Ahead-of-time compilation to a standalone native binary or library via Cranelift (`src/backends/aot/`). |
| Bytecode VM | Compiler to `.adeshbc` bytecode plus a VM interpreter (`src/execution/bytecode/`, `src/execution/vm/`). |
| WASM backend | Compiles `.adesh` to a `.wasm` module (`src/backends/wasm_backend/`, `src/backends/wasm/`); distinct from `crates/adesh-wasm`, which compiles the interpreter itself to WebAssembly for the web editor. |
| GPU backend | MLIR-based GPU execution for CUDA, ROCm, Vulkan, Metal (`src/backends/mlir/gpu.rs`), available in debug builds only. |
| Embedded mode | Minimal runtime profile: stack and arena only, heap and ARC disabled (`RuntimeConfig::embedded`). |

## Tools and ecosystem

| Term | Meaning |
| ---- | ------- |
| `adesh` | The compiler/runtime CLI binary (`src/main.rs`). |
| `adl` | The package manager binary (`src/bin/adl.rs`, implemented in `src/ecosystem/`). |
| ADL | Adesh Dependency Language; the package management ecosystem and manifest format (`docs/ECOSYSTEM_AND_ADL.md`). |
| `adesh.adl` | Project manifest consumed by `adl` (`src/ecosystem/manifest.rs`). |
| `adesh.lock` | Lockfile with pinned versions and SHA-256 integrity (`src/ecosystem/lockfile.rs`). |
| `adl_modules/` | Local directory where resolved dependencies are loaded from. |
| ALS | Adesh Language Server; the LSP implementation (`als/`). |
| ATP | Adesh Transport Protocol; a networking protocol spec in `docs/ATP.md` and `docs/ATP — Adesh Transport Protocol.md`. |
| AdeshBench | The evaluation suite for the AI model (`ai/evaluation/`). |
| `adesh-coder-0.5b` | The bundled AI model (0.5B parameters, Q4_0 quantization, ~275 MB) used by `adesh ai` (`ai/models/`). |
| MCP | Model Context Protocol; `mcp/` exposes `adesh` and `adl` operations to AI assistants. |
| Toolchain | The pinned LLVM/Clang/LLD 23.1.1 (+ MLIR) native tools downloaded by `adesh toolchain` (`src/toolchain/`). |
| `adesh doctor` | Diagnostic command that checks the installation health (`src/toolchain/cli/doctor.rs`). |
| `adesh repair` | Command that fixes common installation problems (`src/toolchain/cli/repair.rs`). |

## Standard library modules

The `.adesh`-authored modules under `src/stdlib/`: `IO`, `Time`, `HTTP`, `TLS`, `WebSocket`, `Crypto`, `Compression`, `Encoding`, `Env`, `Path`, `Process`, `Random`, `System`, `URL`. The Rust-native layers are `adesh_core` (dependency-free primitives), `adesh_alloc` (zero-GC ARC, containers), and `adesh_std` (full OS integration), all under `src/stdlib/`.

## Testing

| Term | Meaning |
| ---- | ------- |
| Criterion | The benchmarking framework used by `benches/benchmarks.rs`. |
| Backend conformance | Cross-backend checks run during tests (`RuntimeConfig::backend_check`, `tests/test_all_backends_input.rs`). |
| `adesh run --test` | How `.adesh`-authored tests are executed through the CLI (`src/testing/`). |

If a term you need is missing, the language guides under `docs/` are the source of truth; this wiki links the relevant guide from each page.
