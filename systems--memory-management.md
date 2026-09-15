# Memory management

AdeshLang's runtime manages memory without a garbage collector: values live on an adaptive stack, in arena and region allocators, or in a configurable dynamic heap allocator, and every owned value is freed deterministically by compile-time drop planning plus RAII free injection. Shared ownership is opt-in through ARC (`share`/`strong`/`weak`) with weak references for cycle breaking, and a process-wide memory policy can disable heap and ARC entirely for embedded targets, leaving stack and arena only.

## Runtime memory model

Safety is decided at compile time ([Memory safety](systems--memory-safety)), which lets the runtime avoid GC bookkeeping. The runtime memory layer in `src/memory/` provides the allocators and ownership primitives that back both the interpreter and AOT binaries. The model has four allocation paths:

- Stack allocation with adaptive growth for function frames and locals.
- Arena and region allocation for short-lived, scope-scoped data.
- A dynamic heap allocator with static, dynamic, and hybrid modes.
- ARC-backed heap objects only where the language expression `share`/`strong`/`weak` is used.

A process-wide `MemoryPolicy` (`src/memory/policies/mod.rs`) governs which paths are legal, and `RuntimeConfig.embedded` (`src/toolchain/config/mod.rs`) disables heap and ARC for embedded targets.

```mermaid
flowchart TD
    P[Compiled program] --> S[Stack frames<br/>adaptive growth]
    P --> AR[Arena / Region allocators<br/>src/memory/allocators]
    P --> DA[DynamicAllocator<br/>static / dynamic / hybrid]
    P --> ARC[ARC shared objects<br/>share / strong / weak]
    S --> AD[AdaptiveMemoryConfig<br/>32MB start, auto-grow to 1GB]
    AR --> BUMP[Bump + reset, page-aligned 4096]
    DA --> OOM[OOM -> LangError, poison in debug]
    ARC --> SO[SharedObject<br/>atomic strong/weak counts]
    ARC --> AM[ArcManager<br/>Mutex-guarded handle table for AOT]
    SO --> WK[weak refs break cycles via upgrade CAS]
    DA -.-> UN[unsafe only: unsafe_heap escape hatch<br/>src/backends/common/heap]
    UN --> LK[leak detector: CFG alloc/free pairing<br/>src/backends/common/leak]
```

## Dynamic allocator

`src/memory/dynamic_allocator.rs` is the general-purpose heap. Its `AllocMode` selects the strategy: `Static` (fixed-size heap that returns an OOM error), `Dynamic` (auto-expanding heap), or `Hybrid` (arena pools for short-lived data with fallback to the heap). Growth follows a `GrowthStrategy` of doubling, linear increment, or slab size classes. The module documents concrete requirements: allocations never overwrite unrelated memory, all sizes are overflow-checked, OOM returns a safe `LangError` through the unified error model, and debug builds poison freed regions. Performance goals are O(1) amortized allocation and JIT fast paths for small objects. `AllocatorConfig` also exposes `debug_poison` and `enable_profiling`; default config starts at a 1MB initial heap with a 1GB cap. `tests/memory_allocator.rs` pins static-mode OOM and dynamic growth behavior.

## Adaptive memory

`src/memory/adaptive/mod.rs` implements automatic stack and heap growth. `AdaptiveMemoryConfig` starts with a 32MB stack, doubles on demand up to a 1GB ceiling, and offers `minimal()` (8MB/64MB) and `performance()` presets. `effective_stack_size` estimates usage from recursion depth (about 50KB per depth for BigInt-heavy code) and `max_recursion_depth` computes a safe depth ceiling with a floor of 500. `MemoryStats` tracks peak stack and heap usage, recursion depth, and allocation count. The same module contains `OptimizedBigInt`, which stores small integers inline as `i64` and only heap-allocates a `bigint` when values overflow. Note that `RuntimeConfig.stack_size` defaults to 128MB and `max_stack_size` to 1GB (`src/toolchain/config/mod.rs`); the adaptive module's own defaults are its fallback when not configured.

## Allocator toolbox

`src/memory/allocators/mod.rs` provides the specialized allocators:

- `Arena`: a bump allocator over a page-aligned (4096-byte) backing buffer, with checked capacity rounding, a 1GB maximum, explicit alignment validation (power-of-two up to 4096), and an exhaustion error instead of silent overflow. `reset` rewinds the cursor for reuse.
- `Region`: scoped allocation inside an arena; dropping or rolling back the region returns the arena cursor to the starting position, and out-of-order region drops are handled.
- `StackAllocator`: temporary stack-like allocation.
- `ThreadLocalAllocator`: per-thread allocation through `alloc` returning a `Vec<u8>`-backed buffer.

## ARC

ARC is the language's shared ownership mechanism, exposed through the `share`, `strong`, and `weak` keywords with `.strong_count()`, `.weak_count()`, `.is_alive()`, and `.upgrade()` methods. The authoritative design notes are in `docs/memory-safety-guide.md` (the `ARC_DESIGN.md` section).

**Canonical interpreter path** (`src/memory/arc/shared_object.rs`). `SharedObject` is a control block plus payload: `strong_count` and `weak_count` are atomic `u64`s, with `control_block_alive` and `payload_destroyed` flags. `allocate_share` creates the object via `Box::into_raw` with strong count 1. Clone increments the strong count with a CAS loop that rejects overflow (`isize::MAX` ceiling) before committing. Drop is a `fetch_sub`; when the last strong reference releases, the payload is destroyed exactly once, and the control block is deallocated only when the weak count also reaches zero. `ensure_control_block` panics on any use of a freed control block, turning use-after-free into a deterministic error. `upgrade()` loads the strong count and CAS-increments from a non-zero value, so a destroyed payload can never be resurrected. Count semantics are precise: `strong_count()` counts live `StrongRef` owners including the implicit one from `share`, and the interpreter uses dedicated dispatch fast paths (`arc_dispatch.rs`, `interpreter_core.rs`, `exec/expression_eval/`) so temporary clones for method dispatch never inflate the visible count. Lifecycle is `NEW -> LIVE (strong >= 1) -> DYING (payload destroyed, strong = 0) -> FREED (last weak released)`.

The ~2ns clone/drop performance figure is not present anywhere in the repository source or docs that were checked. What the code does document is that clone is a single atomic CAS increment and drop is an atomic fetch_sub on the `SharedObject` path, with no mutex; that is the implementation basis any such timing would come from.

**Handle-based manager** (`src/memory/arc/mod.rs`). `ArcManager` stores `ArcMetadata` (atomic strong and weak counts plus the `Value`) in an `ArcId`-keyed map guarded by a process-wide `Mutex`. Its methods (`allocate_arc`, `clone_arc`, `drop_arc`, `create_weak`, `drop_weak`, `get_value`, `set_value`, `strong_count`, `weak_count`) back the AOT bridge. `ThreadMode` (single-thread Rc-style or multi-thread Arc-style) is selected from the memory policy.

**Low-level runtime ARC** (`src/runtime/arc.rs`). A separate `extern "C"` implementation used by the legacy runtime allocates objects with a 16-byte header holding the reference count and an optional destructor function pointer, then returns a user pointer past the header. `arc_alloc`, `arc_alloc_with_drop`, `arc_retain`, `arc_release`, `arc_get_count`, `arc_clone`, and `arc_set_drop_fn` are exported with `#[no_mangle]`. When the last strong reference is released, the destructor runs before deallocation.

**Cycle breaking.** Reference cycles in ARC graphs are handled by weak references: a `weak` binding observes a `share`d object without keeping it alive, and `upgrade()` is the safe, non-resurrecting way to obtain a strong owner. `src/memory/cycle/mod.rs` also provides graph-cycle utilities (Kahn's algorithm, DFS cycle detection, and a Bacon-Rajan-style collector with black/gray/white/purple coloring) intended for ownership-graph analysis, and the compile-time memory safety analyzer runs reference-cycle detection statically.

## RAII

`src/memory/raii/mod.rs` performs a source-level AST transform that injects `free(ptr)` calls at scope boundaries for allocated pointers, in LIFO (reverse declaration) order, covering every control flow exit: scope end, `return`, `break`, and `continue`. It tracks pointers from enclosing scopes for correct cleanup on early exits and skips variables the source already frees explicitly to avoid double free. The transform runs as `transform_ast_with_raii` before HIR lowering (`src/cli/parsing.rs`), so the IR the safety passes and backends see already contains deterministic deallocation. `tests/production_memory_safety_tests.rs` pins deterministic RAII destruction and drop ordering.

## Memory policy and embedded mode

`src/memory/policies/mod.rs` defines the process-wide `MemoryPolicy`: `embedded`, `allow_arc`, `allow_weak`, `allow_heap`, `debug_poison`, and `thread_mode`. `standard()` enables heap and ARC; `embedded()` disables all three (heap, ARC, and weak), leaving stack and arena. The policy is a `OnceLock` set by `set_memory_policy` and read by `memory_policy()`. `src/cli/config.rs` wires `RuntimeConfig.embedded` to `MemoryPolicy::embedded()` and prints "Embedded mode enabled: heap and ARC disabled, stack + arena only". Code that would require the disabled paths panics with an explicit message, for example `assert_arc_enabled`/`assert_weak_enabled` in `src/utils/memory.rs` ("ARC is disabled in the current memory policy (embedded mode). Use stack/arena ownership instead of `share`.").

## Standard library allocator layer

`src/stdlib/adesh_alloc` is the heap-dependent, OS-independent layer 2 of the standard library, built on the same no-GC principle. It exposes an `Allocator` trait with a `GlobalAllocator` implementation, plus `Arc`, `Weak` (with `upgrade` and `strong_count`/`weak_count`), `Box` (unique heap pointer), `Vec`, `String`, `HashMap`/`HashSet`, `BTreeMap`/`BTreeSet`, `BinaryHeap`, `PriorityQueue`, `Queue`, `Stack`, `RingBuffer`, `Slice`, `VecDeque`, and ordered map/set collections. Its module doc lists the design principles: heap-dependent but OS-independent, reference counting instead of GC, a pluggable allocator abstraction, and zero-cost abstractions. `tests/adesh_alloc_integration.rs` exercises the layer.

## ARC bridge C ABI for AOT binaries

AOT-compiled code cannot call into the interpreter's Rust internals, so `src/execution/runtime_core/interpreter/arc_bridge.rs` exposes a C ABI: `adesh_rt_arc_new`, `adesh_rt_arc_clone`, `adesh_rt_arc_drop`, `adesh_rt_arc_get`, `adesh_rt_arc_set`, `adesh_rt_arc_strong_count`, `adesh_rt_arc_weak_count`, `adesh_rt_weak_new`, `adesh_rt_weak_drop`, and `adesh_rt_assert_heap_allowed`. All are `#[no_mangle] extern "C"` functions over a global `Mutex<ArcManager>`, converting between raw 64-bit handles and `Value` payloads (resolving runtime values through the JIT/AOT runtime bridges where available). `src/lib.rs` re-exports the ten functions so AOT static libraries link against them. `adesh_rt_assert_heap_allowed` currently always returns 1 (heap allowed) and is the hook for enforcing heap policies in AOT code. The bridge is what lets Cranelift AOT output share the same ARC semantics and `ArcManager`-based counts as the interpreter without reimplementing reference counting.

## Leak detection tooling and the unsafe heap

The escape hatch for manual memory is the unsafe heap in `src/backends/common/heap/mod.rs`, re-exported as `crate::backends::unsafe_heap` from `src/backends/mod.rs`. It keeps a global registry of live allocations with `PtrState` (alive with size, element size, and owner thread, or freed), XOR-obfuscates pointer handles with a per-process secret so they cannot be guessed, supports typed, bounds-checked load/store via an element-size table, and tags pointers with their variable names for error messages. Arena-style regions pair `begin_region`/`end_region`, and debug builds poison freed memory with `0xDE`. The interpreter core and the VM dispatch `alloc`/`free` and pointer arithmetic through this module.

Leak analysis is compile-time: `src/backends/common/leak/mod.rs` builds a control-flow graph per function and checks that every allocation is freed on every path (including early returns, loop exits, and exception handlers), reporting `PointerNotFreedOnPath`, `DoubleFree`, and `UseAfterFree`. Together with `docs/memory-safety-guide.md`, these define the runtime boundaries of the no-GC model.

## Key source files

| File | Purpose |
| --- | --- |
| `src/memory/dynamic_allocator.rs` | Configurable heap: static, dynamic, and hybrid modes with growth strategies and OOM via `LangError` |
| `src/memory/adaptive/mod.rs` | Adaptive stack/heap growth, memory statistics, `OptimizedBigInt` small-int optimization |
| `src/memory/allocators/mod.rs` | `Arena` (page-aligned bump), `Region` (scoped rollback), `StackAllocator`, `ThreadLocalAllocator` |
| `src/memory/arc/shared_object.rs` | Canonical language-level ARC: `SharedObject`, `StrongRef`/`WeakRef`, CAS clone, upgrade |
| `src/memory/arc/mod.rs` | `ArcManager` handle table with `ArcMetadata`, guarding counts for the bridge |
| `src/memory/cycle/mod.rs` | Cycle detection utilities (Kahn, DFS, Bacon-Rajan collector) for reference graphs |
| `src/memory/policies/mod.rs` | `MemoryPolicy` and `ThreadMode`, process-wide policy setter/getter |
| `src/memory/raii/mod.rs` | AST transform injecting LIFO `free` calls at scope and control-flow exits |
| `src/memory/concurrency/mod.rs` | `Shared<T>`, `Atomic`, `Mutex_<T>`, `RwLock<T>` primitives |
| `src/runtime/arc.rs` | Low-level `extern "C"` ARC with 16-byte header and destructor support |
| `src/utils/memory.rs` | RefCount, ownership tracking, SSO (22 bytes) and SAO (8 elements), bump/arena allocators, debug poisoning |
| `src/execution/runtime_core/interpreter/arc_bridge.rs` | C ABI (`adesh_rt_arc_*`) for AOT binaries, backed by the global `ArcManager` |
| `src/stdlib/adesh_alloc/` | Standard-library layer 2: `Allocator` trait, `Arc`, `Weak`, `Box`, `Vec`, `String`, collections |
| `src/backends/common/heap/mod.rs` | Unsafe heap escape hatch: state-tracked, bounds-checked pointer handles |
| `src/backends/common/leak/mod.rs` | CFG-based leak detection: alloc/free pairing on all paths, double free, use after free |
| `src/cli/config.rs` | Wires `RuntimeConfig.embedded` to `MemoryPolicy::embedded()` |
| `src/toolchain/config/mod.rs` | `RuntimeConfig`: `heap_size`, `stack_size` (128MB), `max_stack_size`, `adaptive_memory`, `embedded` |

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `DynamicAllocator` / `AllocatorConfig` | `src/memory/dynamic_allocator.rs` | Heap with `AllocMode` (static/dynamic/hybrid) and `GrowthStrategy` (doubling/linear/slab) |
| `Arena` / `Region` / `StackAllocator` / `ThreadLocalAllocator` | `src/memory/allocators/mod.rs` | Scope-friendly allocation with reset and rollback |
| `AdaptiveMemoryConfig` / `MemoryStats` | `src/memory/adaptive/mod.rs` | Automatic stack growth and runtime memory accounting |
| `SharedObject` / `StrongRef` / `WeakRef` | `src/memory/arc/shared_object.rs` | Atomic-counted shared payload; weak references that never own the payload |
| `ArcManager` / `ArcMetadata` | `src/memory/arc/mod.rs` | Handle-based ARC table used by the AOT bridge |
| `MemoryPolicy` / `ThreadMode` | `src/memory/policies/mod.rs` | Process-wide rules for heap, ARC, weak, poisoning; single vs multi-thread ARC |
| `ArcDropFn`, `arc_alloc*` / `arc_retain` / `arc_release` | `src/runtime/arc.rs` | Header-based C-ABI reference counting with destructors |
| `Allocator` / `GlobalAllocator`, `Arc`, `Weak`, `Box`, `Vec`, `String` | `src/stdlib/adesh_alloc/` | Pluggable, OS-independent standard-library allocation layer |
| `Shared<T>` / `Atomic` / `Mutex_<T>` / `RwLock<T>` | `src/memory/concurrency/mod.rs` | Concurrency-safe wrappers for shared data |
| `adesh_rt_arc_*` / `adesh_rt_weak_*` / `adesh_rt_assert_heap_allowed` | `src/execution/runtime_core/interpreter/arc_bridge.rs` | C ABI surface for AOT-compiled programs |
| `PtrState` / allocation registry (unsafe heap) | `src/backends/common/heap/mod.rs` | Runtime pointer validation on the escape hatch |

## Integration points

- Allocation paths feed every [execution backend](features--execution-backends): the interpreter and VM dispatch `alloc`/`free` through `unsafe_heap` and the dynamic allocator, and AOT binaries link the `adesh_rt_*` C ABI from `src/lib.rs`.
- The [standard library](features--standard-library) sits on the `adesh_alloc` layer, whose `Arc`/`Weak`/`Box`/`Vec`/`String` collections are the usual allocation surface for programs.
- The [execution engine](systems--execution-engine) (interpreter core, `exec/` expression evaluation) drives ARC dispatch fast paths (`arc_dispatch.rs`) so `share`/`strong`/`weak` counts stay exact at runtime.
- Compile-time drop planning ([Memory safety](systems--memory-safety)) decides what the runtime frees, and the RAII transform runs before HIR lowering, so runtime allocation and compile-time deallocation stay in sync.
- Embedded deployment is a `RuntimeConfig.embedded` flag; see [Security](security) and the execution backend docs for what that disables.
- The leak detector and unsafe heap live under `src/backends/common/` so interpreter, VM, JIT, and AOT share them.

## Entry points for modification

- To add an allocator mode or growth strategy, extend `AllocMode`/`GrowthStrategy` and the match arms in `src/memory/dynamic_allocator.rs`, then add a case to `tests/memory_allocator.rs`.
- To adjust adaptive growth, change `AdaptiveMemoryConfig` defaults or `effective_stack_size` in `src/memory/adaptive/mod.rs`; CLI-facing defaults live in `src/toolchain/config/mod.rs` (`RuntimeConfig`).
- To change ARC semantics (count visibility, upgrade behavior, overflow limits), edit `src/memory/arc/shared_object.rs`; the design notes in `docs/memory-safety-guide.md` document the invariants to preserve.
- To gate heap or ARC at runtime, extend `MemoryPolicy` in `src/memory/policies/mod.rs` and the policy assertions in `src/utils/memory.rs`; embedded wiring is in `src/cli/config.rs`.
- To alter RAII placement, modify `transform_ast_with_raii` in `src/memory/raii/mod.rs` (AST-level free injection) or the drop planner in `src/parsing/drop_insertion.rs`.
- To add C ABI entry points for AOT, implement them in `src/execution/runtime_core/interpreter/arc_bridge.rs` and add the re-export in `src/lib.rs` so AOT static libraries pick them up.
