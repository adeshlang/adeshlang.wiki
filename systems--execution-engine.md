# Execution engine

AdeshLang runs the same validated program through several execution engines: a tree-walking interpreter that is the default and the semantic reference, a bytecode compiler with two virtual machines, and AOT/JIT backends that share the same runtime ABI. This page covers the interpreter, the bytecode path, the runtime core and its NaN-boxed value representation, and the process-level runtime support (C runtime, threading, and the CLI watchdog). Dispatch and backend flags live on the [Execution backends](features--execution-backends) page; ownership and ARC memory rules live on [Memory safety](systems--memory-safety) and [Memory management](systems--memory-management).

## The interpreter: compile-time safety, runtime execution

The interpreter lives under `src/execution/runtime_core/` (re-exported as `runtime`). `src/lib.rs:138` re-exports `Interpreter`, `ModuleLoader`, `ProgramMemoryStats`, and `VariableMemoryInfo` from `src/execution/runtime_core/interpreter_core.rs`, the ~23k-line core file whose doc comment describes it as a feature-rich interpreter with nested environments, fast variable caches, builtins, a promise microtask queue, timers, formatting utilities, REPL support, and a module loader with import semantics.

A program never reaches the runtime unvalidated. The CLI parses and runs the ownership/borrow safety passes before choosing a backend (`cli_impl::check_ownership_and_parse_in` in `src/main.rs`), so the interpreter executes AST/HIR that already passed compile-time checks. Because interpreters and JIT backends consume the same validated IR through the same runtime ABI, sandboxed runs and unoptimized debugging behave like the compiled program.

The interpreter's central data structure is `Exec` in `src/execution/runtime_core/exec/core.rs`:

- `envs: Vec<Env>` is the environment chain, with `current` pointing at the active scope and `free_envs` recycling released scopes ("Rust-like memory safety": scopes are cleared deterministically when released and reused from the free list instead of being reallocated).
- `exec_block` walks statements and returns an `ExecFlow` (`Next`, `Return`, `Break`, `Continue`, `Jump`), running deferred blocks in LIFO order on every exit, following Go's defer behavior where a failing defer is logged but does not abort the others.
- `method_cache`, `recursion_memo`, and `pure_fn_cache` cache method lookup, pure numeric recursion, and function purity so repeated calls skip work.
- `src/execution/runtime_core/exec/stmt.rs` (statement execution) and `src/execution/runtime_core/exec/expression_eval/` (expression evaluation) implement the fetch/eval loop. `src/execution/runtime_core/exec/iterative_eval.rs` is an experimental stack-based expression evaluator that avoids recursion on deeply nested expressions; the production path still uses the recursive evaluator with depth protection.

State is factored into `src/execution/runtime_core/interpreter/state/` (`call_stack.rs`, `scope_stack.rs`, `closures.rs`, `variables.rs`), and builtins are factored into `src/execution/runtime_core/interpreter_impl/builtins/` (`arrays.rs`, `numbers.rs`, `strings.rs`, `sets.rs`, `associated.rs`, `dates.rs`, `testing.rs`). `ModuleLoader` in `src/execution/runtime_core/interpreter/module_loader.rs` drives `import`/`export`: it is constructed with a root directory and caches each imported module's exported object (module path to `Value`) in an `FxHashMap`.

## Memory reporting: `--memory`

`ProgramMemoryStats`, `VariableMemoryInfo`, and `ArrayMemoryInfo` in `src/execution/runtime_core/interpreter/memory_stats.rs` collect runtime memory information during execution. `ProgramMemoryStats` carries total variable bytes and count, per-variable detail (name, type, size, const-ness), array metadata (length, capacity, metadata/data/total bytes), a by-type breakdown, scope/promise/timer/method-cache counts, and a coarse compiler/runtime/heap/stack/static/object/array/string/function-metadata/type-metadata/symbol-metadata split plus method-cache hit counters. The CLI prints it through `src/cli/memory_stats.rs` (`print_memory_stats`) when `adesh run --memory` is set (`--memory`/`--mem` in `src/toolchain/cli/args.rs:319`, consumed in `src/main.rs`).

## Bytecode compiler and virtual machines

`src/execution/bytecode/` compiles a subset of the AST to a custom bytecode, and `src/execution/vm/` interprets it:

- `src/execution/bytecode/bytecode_old.rs` implements two compilers: v1, a stack format with magic `Adesh-BC\n` and opcodes such as `LOAD_CONST`, `PRINT`, `ADD`, `CALL`, plus memory ops (`ALLOC`, `FREE`, `PTR_LOAD`, `PTR_STORE`) and `DEFER_PUSH`; and v2, a register format (`MAGIC_V2`) with basic control flow and direct calls. Both share constant pools and global name tables, and are designed for educational clarity and easy disassembly (`adesh compile`/`adesh disassemble`).
- `src/execution/bytecode/array_ops.rs` holds array operation optimizations for the bytecode path.
- `src/execution/vm/v1_stack.rs` and `src/execution/vm/v2_register.rs` are the two VMs; `src/execution/vm/api.rs` exposes `run_file`, `run_file_with_args`, `run_file_with_writer`, and `run_file_with_writer_and_args` for testing and tooling. Values supported are numbers, strings, null, and `BigInt` in v2.

The bytecode path is a small, self-contained engine: it does not cover the full language surface, which is why the interpreter remains the completeness reference.

## runtime_core and the ARC bridge

`src/execution/runtime_core/mod.rs` re-exports the execution modules and `pub use interpreter::arc_bridge` "for AOT runtime linking". `src/execution/runtime_core/interpreter/arc_bridge.rs` is the C-compatible ARC FFI bridge used by AOT-compiled code (Cranelift): it exposes helper functions that convert raw 64-bit handles to and from `Value`, tracks thread-local `UNSAFE_DEPTH`, and fronts the global `ArcManager` created from the memory policy. The ARC runtime itself is `src/runtime/arc.rs` (16-byte header of reference count plus destructor pointer), and the detailed ownership rules are covered by [Memory safety](systems--memory-safety) and [Memory management](systems--memory-management), so arc_bridge details stay on those pages.

## NaN-boxed values

`src/runtime/nanvalue.rs` (about 72 KB) defines `NanValue`, a `#[repr(transparent)]` wrapper over `u64` that is always exactly 8 bytes, shrinking the value representation from roughly 40 bytes to 8. It packs values into IEEE 754 quiet-NaN patterns:

- Regular doubles and infinities are stored unchanged with full 64-bit precision; float NaN is canonicalized to `0x7FF8_0000_0000_0000`.
- The high 16 bits in `0xFFF8..0xFFFF` tag other types and guarantee bit 51 is set (quiet NaN), avoiding collisions with `-Infinity` (`0xFFF0_0000_0000_0000`).
- `0xFFFA` tags a 48-bit object handle (32-bit index + 16-bit generation) resolved through a chunked-slab `ObjectRegistry`; `0xFFF8`/`0xFFF9` tag 48-bit signed/unsigned integers; `0xFFFC`/`0xFFFD`/`0xFFFE` tag `null`/bools/char; sub-tags under `0xFFFB` encode fixed-width types (`i8`..`u128`, `f32`) with 40-bit payloads.

The memory-safety machinery is inside `nanvalue.rs`: heap values live in a 32-shard chunked-slab registry with atomic reference counting; clone/drop are lock-free compare-and-swap operations on a packed (generation, refcount) state word, avoiding hash-table locks on hot paths; slots transition `FREE -> LIVE -> DYING -> FREE`, and the 16-bit generation detects stale handles after index recycling (ABA prevention), with slots permanently retired at `u16::MAX`. The point of all of this is to save allocations: small values fit inline in the 64-bit word, and the registry replaces per-value heap boxes, so dense structures (arrays, ABI calls) avoid allocation traffic. `src/runtime/abi/conversions.rs` toggles between the AST `Value` and `NanValue`, so ABI-level operations can run on the compact form.

## The ABI layer and the C runtime

`src/runtime/abi/` is the single runtime interface used by interpreter, VM, JIT, and AOT backends:

- `src/runtime/abi/ops.rs` and `src/runtime/abi/ops_nanvalue.rs` implement arithmetic, comparison, and equality over `Value` and `NanValue` pairs (`abi_add`, `abi_cmp_lt`, `abi_equals`, and `_nan` variants), so backends share one definition of a numeric operation.
- `src/runtime/abi/conversions.rs` converts between `Value` and `NanValue`.
- `src/runtime/abi/versioning.rs` defines `AbiAttribute`, `AbiVersion`, `CallingConvention`, `StructLayout`, and `TypeRepr` for stable FFI layouts.

`src/runtime/c_runtime/` wraps the C runtime `src/runtime/c_runtime/adesh_runtime.c` with FFI bindings (compiled only on non-wasm targets). `src/runtime/system/` is the placeholder module for system-level operations, and the lower-level FFI plumbing is shared from `src/backends/common/ffi/`.

## Threading and the CLI watchdog

`src/runtime/thread/mod.rs` is the native OS threading core: no GC, RAII plus `Arc`/`Weak` lifecycle, a monotonic portable `ThreadId`, a diagnostics-only thread registry, park/join/unpark primitives, and `CancellationInner` for cooperative cancellation. Single-threaded programs pay almost nothing: no background threads start until spawn or a pool is used.

The same file hosts the process watchdog. `boot_cli_watchdog(cli: Option<Duration>)` reads `ADESH_RUN_TIMEOUT_MS` and the CLI `--timeout` (`parsed.config.run_timeout`), keeps the earliest deadline if called more than once, and spawns an `adesh-watchdog` thread that kills the process with exit code 124 when the deadline passes, printing a message to stderr. `src/main.rs:99` calls `boot_cli_watchdog` before spawning the main execution thread (with a configurable stack size to avoid stack overflow in debug builds), and `disarm_watchdog` runs after the main thread joins so a finished program exits immediately. The watchdog guarantees that a hung program cannot leave the CLI or CI hanging forever.

## Why the interpreter stays the semantic reference

Every backend is expected to produce the same results, and the interpreter defines those results. `src/backends/interpreter_backend/engine.rs` runs VIR lowered to `InterpreterOp` on a small stackless engine with a simulated heap (`HashMap<u64, Value>`), which is useful for cross-checking the VIR pipeline without a full runtime. Backend conformance is exercised two ways: the built-in `adesh run --test` runner can execute every test across backends and report a comparison matrix (`--backend-check`, see [Testing infrastructure](systems--testing-infrastructure)), and `tests/backend_semantic_equivalence.rs` plus `tests/test_all_backends_input.rs` assert that runtime ABI operations agree across backends. When a JIT or AOT result diverges, the interpreter's output is the reference.

## Key abstractions

| Abstraction | Location | Role |
| ----------- | -------- | ---- |
| `Interpreter` | `src/execution/runtime_core/interpreter_core.rs` | The tree-walking interpreter: scopes, builtins, promises, timers, REPL, module loading |
| `Exec` | `src/execution/runtime_core/exec/core.rs` | Execution context: environment vector, scope free list, deferred blocks, caches |
| `Env` / `ScopeStack` / `CallStack` | `src/execution/runtime_core/interpreter/state/` | Lexical environments, scope and call stack management |
| `ModuleLoader` | `src/execution/runtime_core/interpreter/module_loader.rs` | Import/export cache for the module system |
| `ProgramMemoryStats` / `VariableMemoryInfo` / `ArrayMemoryInfo` | `src/execution/runtime_core/interpreter/memory_stats.rs` | Runtime memory reporting for `adesh run --memory` |
| `NanValue` | `src/runtime/nanvalue.rs` | 8-byte NaN-boxed value with atomic registry and lock-free clone/drop |
| ABI ops | `src/runtime/abi/` | One shared definition of arithmetic/comparison/equality over `Value` and `NanValue` |
| `OpCode` / `BytecodeModule` | `src/execution/bytecode/bytecode_old.rs` | Stack (v1) and register (v2) bytecode formats |
| v1/v2 VMs | `src/execution/vm/` | Interpreters for the two bytecode formats |
| `InterpreterEngine` | `src/backends/interpreter_backend/engine.rs` | Executes VIR `InterpreterOp` lists with a simulated heap |

## How a program runs

```mermaid
flowchart LR
    S[".adesh source"] --> L[Lexer] --> P[Parser] --> H["Validated AST / HIR<br/>(safety passes)"]
    H --> I["Interpreter (runtime_core)"]

    subgraph Loop["Interpreter loop"]
        A["fetch + eval statements<br/>(exec/stmt.rs)"] --> B["Env scopes, free-list recycling<br/>(Exec)"]
        B --> C["Value representation<br/>(parsing::ast::Value)"]
        C --> D["stdlib builtins + FFI<br/>(interpreter_impl/builtins)"]
        D --> E["ARC ops<br/>(runtime/arc.rs)"]
        E --> A
    end

    H --> BC["Bytecode compiler<br/>(execution/bytecode)"]
    BC --> VM["VM v1 stack / v2 register<br/>(execution/vm)"]

    I --> M["ProgramMemoryStats<br/>(adesh run --memory)"]
    W["Watchdog<br/>(ADESH_RUN_TIMEOUT_MS)"] -. deadline .-> S
```

## Integration points

- `src/main.rs` `real_main` parses flags, runs ownership checks, selects a backend, and routes the interpreter path through `cli_impl::run_with_interpreter`, printing memory stats and flushing `fast_print`/`stdio` buffers before an explicit exit.
- `RuntimeConfig` in `src/toolchain/config/` carries run flags (backend, timeout, stack size, memory reporting) into the interpreter path.
- All backends call `src/runtime/abi/` operations for semantic parity; AOT-compiled code links the ARC bridge C ABI in `src/execution/runtime_core/interpreter/arc_bridge.rs`.
- `src/runtime/thread/mod.rs` is used by the scheduler (`src/runtime/scheduler/`) and the stdlib's async/thread modules, and by `src/main.rs` for the watchdog.
- The interpreter drives the WebAssembly binding in `crates/adesh-wasm` and the mobile runtime bridge.

## Entry points for modification

- Add a statement or expression form: touch `src/parsing/ast/`, the executor in `src/execution/runtime_core/exec/stmt.rs` / `expression_eval/`, and the type checks in `src/execution/runtime_core/interpreter/type_checking.rs`.
- Add a builtin: extend `src/execution/runtime_core/interpreter_impl/builtins/` (or `src/runtime/stdlib/`) and register it where native functions are wrapped (`src/execution/runtime_core/interpreter/helpers.rs`).
- Change value representation: `src/runtime/nanvalue.rs`, plus the conversions in `src/runtime/abi/conversions.rs`.
- Change memory reporting: extend the structs in `src/execution/runtime_core/interpreter/memory_stats.rs` and the printer in `src/cli/memory_stats.rs`.
- Change bytecode or its VMs: `src/execution/bytecode/bytecode_old.rs` and `src/execution/vm/`.
- Tune process protection: `boot_cli_watchdog` / `install_process_watchdog` in `src/runtime/thread/mod.rs`.
