# Async and concurrency

AdeshLang has two cooperative concurrency layers: a Promise/microtask async model (`async fn`, `await`, the `spawn` expression, timers) and native OS threads exposed through the `thread` module. The async model is the interpreter's own event loop (or the JIT's global promise registry); it does not run on tokio, which appears only inside the HTTP server standard library. Thread-shared state is protected by a thread-ownership rule enforced by the runtime rather than by a garbage collector.

The consolidated user documentation is `docs/async-concurrency-guide.md`, which merges nine documents covering promises, microtasks, JIT async, the concurrency module, thread safety, the threading API, and the memory model.

## The language surface

Async programs use Promises with an executor function, `async fn` declarations, and `await` expressions:

- `Promise(fn(resolve, reject) { ... })` runs its executor synchronously; `resolve(value)` and `reject(reason)` settle the promise.
- `.then(onFulfill, onReject)` returns a downstream promise that settles with the handler's return value, or is rejected if the handler throws. `.catch(onReject)` is `.then(undefined, onReject)`.
- `async fn` calls return a Promise immediately; the body runs as a microtask. `await` suspends until the awaited promise settles, then yields its value or throws on rejection. At interpreter top level (REPL and `run`), `await` blocks for script convenience.
- Combinators: `Promise.all`, `Promise.race`, `Promise.any`, and `Promise.allSettled`.
- Timers: `setTimeout(fn, ms)`, `setInterval(fn, ms)`, `clearTimeout(id)`, `clearInterval(id)`. Callbacks are delivered as microtasks.
- `spawn { ... }` starts an async task; `spawn` is a lexer keyword (`TokenKind::Spawn` in `src/parsing/lexer.rs`), parsed as `ExprKind::Spawn` in `src/parsing/parser/expressions_unary.rs` and lowered to `HirExpr::Spawn` ("spawn an async task") in `src/parsing/hir.rs`.

From `examples/async/full_async_demo.adesh`:

```adesh
async fn fetchData(id) {
    return "data_" + id;
}

async fn compute() {
    let a = Promise(fn(resolve, reject) { resolve(5); });
    let b = Promise(fn(resolve, reject) { resolve(7); });
    let valA = await a;
    let valB = await b;
    return valA + valB;
}

async fn main() {
    let p4 = Promise(fn(resolve, reject) { resolve(10); });
    let p4_chained = p4.then(fn(v) { return v * 2; }).then(fn(v) { return v + 5; });
    let val4 = await p4_chained;

    let pa = Promise(fn(resolve, reject) { resolve("A"); });
    let pb = Promise(fn(resolve, reject) { resolve("B"); });
    let all_results = await Promise.all([pa, pb]);

    let timer_result = await setTimeout(fn() {
        print("   Timer callback executed!");
        return "timer_done";
    }, 10);
}
```

Combinator tests, including `Promise.race` with two timer-backed promises, are in `examples/async/promise_combinators_test.adesh`. The remaining files in `examples/async/` cover closure capture in executors (`closure_capture_test.adesh`, `async_safe_closure.adesh`), error propagation (`errors.adesh`), generics (`async_generics.adesh`), and a JIT-oriented suite (`native_async_test.adesh`, `basics_jit.adesh`).

## Microtask scheduling in the interpreter

The interpreter keeps its own FIFO microtask queue in `src/execution/runtime_core/interpreter_core.rs`:

```rust
microtasks: VecDeque<Box<dyn FnOnce(&mut dyn InterpreterEnv) + 'static>>,
microtasks_running: bool,
```

`enqueue_microtask` queues a closure; `run_microtasks` drains the queue, executing one microtask at a time and draining native side effects between executions. The native side-effect queue is a thread-safe queue used by native code and other threads to request actions that must run on the interpreter thread: register a promise, attach a handler, resolve or reject a promise, or enqueue a microtask. Timers are a background thread that posts timer ids into the interpreter's timer channel; the interpreter converts each timer event into a microtask that calls the user callback. Handler invocation order equals attachment order, and a long-running microtask blocks other microtasks and timers.

```mermaid
flowchart TD
    exec["Promise executor<br/>(runs synchronously)"] --> res["resolve(value) / reject(reason)"]
    res --> nse["Native side-effect queue<br/>(thread-safe, cross-thread requests)"]
    nse --> drain["Interpreter main loop<br/>drains side effects"]
    timer["Timer thread<br/>(setTimeout / setInterval)"] --> tc["Timer channel"]
    tc --> drain
    drain --> settle["settle_promise_fulfill /<br/>settle_promise_reject"]
    settle --> mq["Microtask queue (FIFO)"]
    mq --> handler["Handler microtask runs user callback"]
    handler -->|"returns value"| settle2["Settle downstream promise"]
    handler -->|"returns promise R"| attach["Attach then-handler to R<br/>so downstream follows R"]
    handler -->|"throws"| reject2["Reject downstream promise"]
    settle2 --> mq
    reject2 --> mq
```

Interpreter-level async supports `await delay(ms)`, all four combinators, timers, nested async functions, manual promise chains, try/catch of rejections, and clean event-loop exit when no work remains. The `async_runtime` standard library module (`src/runtime/stdlib_src/async_runtime/mod.rs`) integrates with this queue via native side effects.

## The JIT promise runtime

The JIT backend implements async natively rather than falling back to the interpreter (`docs/async-concurrency-guide.md`, "Async/Await Implementation Summary"):

- A global promise registry `PROMISE_RUNTIME` in `src/backends/builtins.rs`, a thread-safe `RwLock<FastMap<PromiseId, PromiseEntry>>`.
- Promise values are shared as `Arc<RuntimeValue>` (aliased `SharedValue`) to avoid cloning across promise boundaries; states are `Pending`, `Fulfilled(SharedValue)`, `Rejected(SharedValue)`.
- A separate microtask queue (`Mutex<VecDeque<Microtask>>`) schedules continuations.
- Lambdas compile to named functions in the LIR module via `LirInst::ConstFunc` in `src/backends/lir.rs`; `Promise(fn(resolve, reject) { ... })` lowers in `src/backends/lir_lower.rs` to a `__lambda_N` body plus `__make_resolve(promise)` and `__make_reject(promise)` callbacks that capture the promise id.
- The `runtime_await` builtin busy-waits on promise state while pumping microtasks, returning non-promise values immediately, with a 1,000,000-iteration timeout guard.

Documented JIT limitations: `async fn` syntax, `Promise.then`/`catch` chaining, the combinators, and closure capture from outer scope are not implemented in JIT; callbacks cannot be invoked from the timer thread; and module `import` statements are not resolved by HIR/LIR, so imported bindings are `null` in JIT runs. Basic promises, `await`, and `Promise.all`/`any`/`race` on immediately resolved promises do work. The interpreter (`--interpreter`) is the full-support mode for async code that uses imports or timers.

## Threads

Threads are an explicit import, not globals: `import thread;`, `import Thread;`, or `import std:thread;` binds both `thread.` and `Thread.` to the same module (built in `src/runtime/stdlib_src/concurrency/thread_api.rs`, registered alongside the concurrency module in `src/runtime/stdlib_src/concurrency/api.rs`). Unimported `thread.spawn` is an error. There is no background scheduler until spawn or a pool is used, so single-threaded programs pay almost nothing.

From `docs/async-concurrency-guide.md` (THREADING.md section):

```adesh
import thread;

let handle = thread.spawn(fn() {
    print("hello");
    return 42;
});
let result = handle.join();
```

The API surface:

- **Spawn:** `thread.spawn(fn)`, `spawn_named(name, fn)`, `handle.join()` / `join_timeout(ms)` / `detach()`, `is_finished()`, `id()`, `name()`. Joinable handles join on drop (C++ `jthread`-like); call `detach()` to opt out.
- **Builder and scopes:** `thread.builder().name("worker").stack_size(4 * 1024 * 1024).spawn(fn) { }`; `thread.scope(fn(scope) { scope.spawn(...) })` joins every scoped child before returning, so stack borrows stay valid.
- **Scheduling:** `yield()`, `sleep(ms)`, `sleep_until(epoch_ms)`, `park()`, `unpark(id)`, `hardware_concurrency()`, `cpu_count()`. Sleep is a real OS sleep; numbers are milliseconds.
- **Locks:** `Mutex`, `RwLock`, `Condvar`, `Semaphore`, `Barrier`, `Latch`, `Once`, `WaitGroup`, all with `lock` / `try_lock` / `lock_timeout` naming. `Mutex.with(fn)` unlocks even if the callback returns early.
- **Atomics:** `thread.Atomic.AtomicI64.new(0)` plus Bool/U64/Ptr widths, with load, store, swap, compare_exchange, fetch_add/sub/and/or/xor/min/max, wait, notify_one, notify_all, and order strings `Relaxed`, `Acquire`, `Release`, `AcqRel`, `SeqCst` (default `SeqCst`).
- **Channels:** `Channel.create(cap?)`, `bounded(n)`, `unbounded()`; senders `send`, `try_send`, `send_timeout`, `close`, `clone`; receivers `recv`, `try_recv`, `recv_timeout`, `clone`; and `channel.select([{recv: rx}, {timeout: 10}, {default: true}])` for multi-channel waits.
- **Pools and parallel helpers:** `ThreadPool.new(n)` with `execute`, `submit` (future-style `.get`), `shutdown`, `join`; `thread.parallel_map`, `parallel_for`, `parallel_reduce`, `parallel_each` use workers instead of one OS thread per element.
- **Cancellation:** cooperative only, via `thread.CancellationSource.new()` and `src/runtime/thread/mod.rs`'s `CancellationInner` (`cancel()` / `is_cancelled()`). There is no forced thread kill, because killing a thread that owns a mutex or allocator corrupts the process.
- **Platform-specific:** `set_affinity` / `get_affinity` / `set_priority` / `get_priority` fail clearly when the OS cannot implement them.

`Rc` and `RefCell` cannot cross threads; shared mutable state uses `Arc`/`Shared` plus `Mutex`/`RwLock`/atomics, matching the zero-GC model in [Memory management](systems--memory-management).

## The Rust host layers

Four modules under `src/runtime/` and `src/backends/common/` implement what the thread module exposes:

- `src/runtime/thread/mod.rs` - the native OS threading core: monotonic never-reused `ThreadId`s, a diagnostics-only registry (not on the spawn/join/lock fast path), park/unpark/sleep helpers, cancellation flags, thread naming through `platform.rs`, and a process watchdog. `install_process_watchdog(timeout)` arms a deadline; the watchdog thread exits the process with status 124 if it fires. `boot_cli_watchdog` (called from `src/main.rs` with `RuntimeConfig.run_timeout` or `ADESH_RUN_TIMEOUT_MS`) arms it for CLI runs, and `disarm_watchdog` lets a finished program exit immediately.
- `src/runtime/scheduler/` - a work-stealing parallel scheduler, initialized lazily through a `OnceLock` global so it costs nothing until a parallel op runs. One worker queue per logical CPU core (`worker.rs`); queues steal from the back when they hold more than one chunk. `parallel_for` splits a `[start, end)` range into static chunks of at least 64 iterations, distributes them round-robin, and the main thread participates in stealing; ranges under 256 iterations run sequentially to avoid thread overhead. `parallel_reduce` runs chunk-local folds for arrays of 1024 elements or more (chunk size at least 256) and combines partials sequentially. `is_parallel_runtime_active` reports whether the scheduler was ever initialized.
- `src/backends/common/concurrency/mod.rs` - cross-backend abstractions shared by the execution engines: a `Task` system with `TaskState` (Ready/Running/Waiting/Completed/Failed/Cancelled), an `AsyncRuntime` event loop (task table, ready queue, condvar waker, worker threads), a `ThreadPool`, `ParallelConfig`-driven `parallel_map` / `parallel_reduce` / `parallel_for`, a generic `Channel<T>`, `AdeshMutex`, `AdeshRwLock`, `AtomicCounter`, `Barrier`, and a `Tensor` type for batch-friendly math. The module is marked infrastructure for future async runtime features.
- `src/memory/concurrency/mod.rs` - concurrency-safe memory primitives: `Shared<T>` (an `Arc` wrapper for immutable sharing), an `Atomic` enum over U64/Bool, `Mutex_`, `RwLock_`, a `ThreadSafe` marker trait, and `assert_thread_safe_access`, a debug-build check that the accessing thread owns the value.
- `src/runtime/scheduler/sync.rs` - atomics with explicit memory orderings (`AdeshAtomicBool`/`U64`/`I64`/`U32`/`I32`), `AdeshMutex`, `AdeshRwLock`, a generation-counted `AdeshBarrier`, a counting `AdeshSemaphore`, `AdeshOnce`, `AdeshCondvar`, and a cache-line-padded `PaddedAccumulator` to prevent false sharing.

The interpreter also exposes the sequential `parallel_map(array, fn)`, `parallel_reduce(array, init, fn)`, and `parallel_for(start, end, fn)` builtins documented in `docs/async-concurrency-guide.md` (concurrency_module.md section). They work with all function kinds in interpreter mode and may return `null` in JIT mode; the work-stealing scheduler and the `Parallel` module in [SIMD and parallel](features--simd-parallel) are the parallel-execution path.

## Thread safety and the memory model

The memory model (`docs/async-concurrency-guide.md`, MEMORY_MODEL.md section) defines happens-before through program order plus synchronizes-with edges: parent writes before `spawn` are visible to the child; child completion is visible after `join`; mutex unlock synchronizes with the next lock; channel send synchronizes with the matching recv; atomic `Release` stores synchronize with `Acquire` loads that read them. Safe programs must not data-race; `unsafe` code may, and documents it.

On top of that sits a thread-ownership model (concurrency_safety.md section): every allocated pointer is tagged with its owning thread, writes from another thread are a runtime error with a clear message, cross-thread reads produce a warning, and freeing requires the owner. Detection is identical across the interpreter, Cranelift JIT, bytecode VM, AOT, and WASM backends, and it is not optimized away in release builds. Safe patterns are mutex-protected writes, ownership transfer over channels, atomics, and thread-local storage; `ADESH_DEBUG_THREADS=1` and thread names make the diagnostics clearer.

## Where tokio actually is

`tokio` is a workspace dependency (`Cargo.toml`, features `rt`, `rt-multi-thread`, `macros`, `net`, `sync`, `io-util`), but the language's async model does not map onto it. The only in-tree user is the HTTP server standard library, `src/runtime/stdlib_src/http/server/server.rs`, which builds a multi-thread tokio runtime and `tokio::spawn`s connection handlers when a server program accepts requests. Promises, microtasks, timers, and `spawn` run on the interpreter's queue or the JIT's `PROMISE_RUNTIME` as described above.

## Tests

- `tests/async.rs` - interpreter-level async: `promise_then_chaining`, `async_function_returns_promise`, `set_timeout_fires`.
- `tests/thread_runtime.rs` - 14 tests running source through `Interpreter` + `ModuleLoader` on a dedicated thread: thread identity and CPU count, spawn/join, native methods on spawned threads, mutex sharing across spawn, `Mutex.with`, bounded channels, atomic fetch_add, WaitGroup and Once with timeouts, pool join timeout after shutdown, import aliasing (`import thread;` vs `import Thread;`), sleep/yield, unique native thread ids, and a mutex/barrier smoke test.
- `tests/thread_stress.rs` - `stress_atomic_counter`, `stress_mutex`, and `bench_uncontended_mutex_debug`.
- `tests/production_concurrency_tests.rs` - end-to-end scenarios: a producer/consumer channel pipeline, atomic fetch operations across threads, and a thread pool with parallel reduction.
- `examples/async/` - the feature demos listed above; the guide also references interpreter-format suites `async.ind` and `async_errors.ind`.

Test infrastructure is described in [Testing infrastructure](systems--testing-infrastructure).

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/execution/runtime_core/interpreter_core.rs` | Interpreter microtask queue, promise settlement, native side effects, timer channel drain |
| `src/backends/builtins.rs` | JIT `PROMISE_RUNTIME` registry, resolve/reject makers, `runtime_await`, sleep |
| `src/backends/lir.rs` | `LirInst::ConstFunc` for compiled function references |
| `src/backends/lir_lower.rs` | Lambda lowering and the promise executor pattern (`__lambda_N`, `__make_resolve`, `__make_reject`) |
| `src/backends/jit.rs` | ConstFunc handling and callback invocation in the JIT |
| `src/parsing/lexer.rs` | `spawn` keyword token |
| `src/parsing/hir.rs` | `HirExpr::Spawn` / `HirExpr::Await` |
| `src/runtime/thread/mod.rs` | Native threading core: ThreadId, registry, cancellation, process watchdog |
| `src/runtime/thread/platform.rs` | OS thread naming and logical CPU count |
| `src/runtime/scheduler/mod.rs` | Global lazy scheduler, `parallel_for` / `parallel_reduce` entry points, active task counting |
| `src/runtime/scheduler/worker.rs` | Work-stealing `Scheduler` and per-worker queues |
| `src/runtime/scheduler/sync.rs` | Atomics with explicit orderings, mutex/rwlock/barrier/semaphore/once/condvar |
| `src/runtime/scheduler/channel.rs` | Channel primitive for the scheduler |
| `src/runtime/stdlib_src/concurrency/api.rs` | `thread` / `Thread` module registration and construction |
| `src/runtime/stdlib_src/concurrency/thread_api.rs` | Language-level thread API (spawn, join, locks, channels, pools) |
| `src/runtime/stdlib_src/async_runtime/mod.rs` | async_runtime stdlib module bridging to the microtask queue |
| `src/runtime/stdlib_src/http/server/server.rs` | The tokio-based HTTP server stdlib |
| `src/backends/common/concurrency/mod.rs` | Cross-backend task system, AsyncRuntime, ThreadPool, parallel helpers, Channel |
| `src/memory/concurrency/mod.rs` | `Shared`, `Atomic`, `Mutex_`, `RwLock_`, thread-ownership checks |
| `docs/async-concurrency-guide.md` | Consolidated guide: promises, microtasks, JIT async, thread API, memory model |
| `examples/async/` | Promise, combinator, timer, closure, and error demos |

## Entry points for modification

**Changing promise or microtask semantics.** Interpreter behavior lives in `src/execution/runtime_core/interpreter_core.rs` (`enqueue_microtask`, `run_microtasks`, the settle functions); JIT behavior lives in `src/backends/builtins.rs` with lowering in `src/backends/lir_lower.rs`. Both must move together: the guide documents interpreter and JIT as separate implementations with different feature coverage, and cross-thread code must go through the native side-effect queue rather than mutating interpreter state directly.

**Adding a thread API.** Extend `src/runtime/stdlib_src/concurrency/thread_api.rs` (or `atomic_api.rs`, `channel_api.rs`, `sync_api.rs`, `pool_api.rs`) so both the `thread` and `Thread` bindings pick it up, and implement the host side in `src/runtime/thread/mod.rs` or `src/runtime/scheduler/sync.rs`. Keep the API classification honest: blocking vs non-blocking, lock-free vs not, and no forced thread kill.

**Improving JIT async.** The documented gaps are `async fn` syntax, `.then`/`.catch` chaining, combinators, closure capture, timer callbacks, and import resolution in HIR/LIR. Each needs work in the lowering (`src/backends/lir_lower.rs`), the runtime (`src/backends/builtins.rs`), and the JIT callers (`src/backends/jit.rs`, `adaptive_jit.rs`, `tiered_jit.rs`).

**Tuning parallel scheduling.** Chunking thresholds (256 for `parallel_for`, 1024 for reduce, minimum chunk 64) are constants in `src/runtime/scheduler/worker.rs`; the scheduler currently relies on the main thread participating in stealing rather than persistent worker threads, which `ensure_workers` flags as the production upgrade point.

## Related pages

- [SIMD and parallel](features--simd-parallel) - the `Parallel` module and the work-stealing scheduler in data-parallel use
- [Execution backends](features--execution-backends) - interpreter vs JIT vs AOT differences that drive async support levels
- [Memory management](systems--memory-management) - `Arc`/`Weak`, the zero-GC model the thread-safety rules build on
- [Standard library](features--standard-library) - where `thread` and `async_runtime` sit among the stdlib modules
- [Language surface](features--language-surface) - `async fn`, `await`, and `spawn` syntax
- [Testing infrastructure](systems--testing-infrastructure) - the concurrency test suites
