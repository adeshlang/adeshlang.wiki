# SIMD and parallel execution

AdeshLang accelerates numeric array code in two ways: SIMD vector operations exposed through the `Simd` module and element-wise operators, and thread-parallel execution through the `Parallel` module and the work-stealing scheduler. A shared cost model decides per loop whether scalar, SIMD, parallel, or parallel-plus-SIMD execution is cheapest. The vectorization machinery lives in `src/ir/simd/` and `src/runtime/simd/`; parallelism lives in `src/ir/parallel/`, `src/runtime/scheduler/`, and `src/runtime/stdlib_src/concurrency/parallel_ops.rs`.

There is no inline assembly in the language. Grep finds no `inline_asm` in `src/` and no inline-asm syntax in the docs; the only `asm` surface is the compiler's `--emit-asm` / `-S` output flags, which emit assembly text as an AOT artifact and are noted in the CLI help as "not yet fully implemented".

## The Simd module

`import Simd;` binds a namespace of vector math built in `src/runtime/stdlib_src/simd/mod.rs` and backed by `src/runtime/simd/ops.rs`:

From `examples/simd/vector_add.adesh`:

```adesh
import Simd;

let a = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0];
let b = [10.0, 20.0, 30.0, 40.0, 50.0, 60.0, 70.0, 80.0];

// Element-wise addition (SIMD-vectorized automatically via operators too)
let c = a + b;
print("a + b = ", c);

// Broadcasting: array + scalar
let d = a + 100.0;

// Namespace methods
let total = Simd.sum(a);
let avg = Simd.mean(a);
let dot = Simd.dot(a, b);

// Vector instance object - object.method() pattern
let v = Simd.vector(a);
print("v.sum() = ", v.sum());
print("v.dot(b) = ", v.dot(b));

// Fused expression (single pass, no temporaries)
let d_arr = [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0];
let fused = Simd.fusedMulAdd(a, b, d_arr);
let fused_sqrt = Simd.fusedSqrtMulAdd(a, b, c_arr);
```

The operators `a + b`, `a * b`, and `scalar * array` work without the import and are element-wise, NumPy-style, not concatenation; concatenation is `Simd.concat(a, b)`. The full method set, documented in `examples/simd/simd_parallel.md`, is `sum`, `mean`, `min`, `max`, `abs`, `sqrt`, `dot`, `add`/`sub`/`mul`/`div`, `fusedMulAdd`, `fusedSqrtMulAdd`, `concat`, and `vector`, with instance methods `sum()`, `mean()`, `min()`, `max()`, `abs()`, `sqrt()`, `len()`, `dot(other)`, `add(other)`, `mul(other)`, `scale(scalar)`, and `toArray()`.

Reductions mix both modules, as in `examples/simd/reductions.adesh`:

```adesh
import Simd;
import Parallel;

let data = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0,
            9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0];

let mn = Simd.min(data);
let mx = Simd.max(data);
print("Simd.min = ", mn, " Simd.max = ", mx);

let squares = [1.0, 4.0, 9.0, 16.0, 25.0];
print("Simd.sqrt = ", Simd.sqrt(squares));

// Parallel namespace
let parallel_total = Parallel.sum(data);
print("Parallel.sum = ", parallel_total);
print("Parallel.workers() = ", Parallel.workers());
```

The remaining examples are `examples/simd/dot_product.adesh`, `examples/simd/explicit_simd.adesh` (explicit `Simd.add`/`Simd.mul` and instance methods), and `examples/simd/matrix_simd.adesh`. The parallel examples are `examples/parallel/parallel_for.adesh`, `parallel_reduce.adesh`, and `matrix_parallel.adesh`, plus a 20KB `examples/parallel/README.md` implementation guide.

## SIMD types and IR

`src/ir/simd/` is an architecture-neutral SIMD IR layer, described in `src/ir/simd/mod.rs` as lowered to native vector instructions via the Cranelift/LLVM backends, with x86 (SSE/AVX/AVX2/AVX-512) and ARM (NEON/SVE) targets.

- `types.rs` defines `SimdElement` (i8 through u64, f32/f64, bool), `SimdType { element, lanes }`, and `SimdIsa` (Scalar, Sse2, Sse42, Avx, Avx2, Avx512, Neon, Sve) with per-ISA lane maximums from register width (16 bytes SSE/NEON, 32 AVX/AVX2, 64 AVX-512, 256 for scalable SVE). Two annotation forms parse: `vec4<f32>` and `Simd<f32, 4>` (also `Simd<f64, 8>`), and `Simd<T, N>` is recognized by the parser's type annotation handling in `src/parsing/parser/type_annotations.rs`.
- `instructions.rs` defines the SSA-style `SimdInst` set: construction (splat, aligned/unaligned load/store, masked load/store), arithmetic (add, sub, mul, div, neg, abs, sqrt, Fma, min, max, floor, ceil, round), bitwise ops, comparisons and select/blend, shuffle/permute, horizontal reductions (ReduceAdd/Mul/Min/Max), and extract/insert lane, grouped into `SimdBlock` and `SimdFunction`.
- `vectorize.rs` holds the `AutoVectorizer`: `vectorize_loop(iterations, element_type, op, alias_safe)` analyzes a candidate through `analysis.rs`, selects a strategy, and emits a conceptual load/op/store `SimdBlock` plus a scalar remainder iteration count.
- `cost_model.rs` picks between `ExecutionStrategy::Scalar`, `Simd`, `Parallel`, and `ParallelSimd` using estimated costs: SIMD needs at least 8 iterations (`min_simd_iterations`), parallel at least 1024 (`min_parallel_iterations`), with `thread_overhead_cost` 1000 and `simd_setup_cost` 10.
- `lowering.rs` detects the host ISA at runtime (`detect_host_isa`, using `std::arch::is_x86_feature_detected!` on x86-64, NEON on aarch64, Scalar otherwise) and validates vector widths against it.

```mermaid
flowchart TD
    loop["Loop candidate<br/>(iterations, element type)"] --> analysis["Independence + alias analysis<br/>src/ir/simd/analysis.rs"]
    analysis -->|"not independent / unsafe aliasing"| scalar["Scalar fallback<br/>+ diagnostic"]
    analysis -->|"candidate accepted"| cost["Vectorization cost model<br/>src/ir/simd/cost_model.rs"]
    cost -->|"iters < 8"| scalar
    cost -->|"SIMD cheapest"| simd["Simd strategy: SimdBlock<br/>load / op / store + remainder"]
    cost -->|"iters >= 1024, cores win"| par["Parallel strategy<br/>src/ir/parallel/transform.rs"]
    simd --> lower["SimdLowerer validates width<br/>against host SimdIsa"]
    par --> sched["Work-stealing scheduler<br/>src/runtime/scheduler/"]
    lower --> runtime["Runtime dispatch on cached CpuFeatures<br/>lanes = register width / element size"]
    sched --> runtime
    runtime --> out["Vector-width chunks<br/>+ scalar remainder loop"]
```

## Runtime SIMD dispatch

`src/runtime/simd/` executes the fast paths:

- `cpu_features.rs` caches a global `CpuFeatures` snapshot in a `OnceLock` (zero cost until the first SIMD op), detecting SSE2/SSE4.2/AVX/AVX2/AVX-512 or NEON and deriving f32/f64 lane counts.
- `ops.rs` implements element-wise array math. `simd_add_f64` and `simd_mul_f64` chunk arrays by detected lane count and handle the non-multiple-of-lanes tail in a scalar remainder loop; `array_add` first classifies the operands through `broadcast.rs` (`detect_broadcast` distinguishes element-wise, scalar-right, scalar-left, and incompatible), extracts f64 slices from any numeric element type, and falls back to generic element-wise ops when extraction fails.
- `fusion.rs` provides the single-pass `fused_mul_add` and `fused_sqrt_mul_add` behind `Simd.fusedMulAdd` / `Simd.fusedSqrtMulAdd`.
- `value.rs` defines `SimdValue`, the runtime vector value (unified f64 lane storage, typed ops cast as needed) with arithmetic, min/max, `fma`, and horizontal `reduce_add`/`reduce_mul`/`reduce_min`/`reduce_max`.

## The Parallel module

`import Parallel;` binds the namespace built in `src/runtime/stdlib_src/concurrency/parallel_ops.rs`: `map(arr, fn)`, `reduce(arr, init, fn)`, `forEach(start, end, fn)`, `sum(arr)`, and `workers()`. `forEach` runs ranges under 256 iterations inline (matching the scheduler's sequential threshold) and for larger ranges chunks the range by `num_workers()` with a minimum chunk size of 64, dispatching through `src/runtime/scheduler/parallel_for`.

From `examples/parallel/parallel_for.adesh`:

```adesh
import Parallel;
let a = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0,
         9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0];
let b = [10.0, 20.0, 30.0, 40.0, 50.0, 60.0, 70.0, 80.0,
         90.0, 100.0, 110.0, 120.0, 130.0, 140.0, 150.0, 160.0];

let c = a + b;
let total = Parallel.sum(c);

Parallel.forEach(0, 10, fn(i) {
    print("iteration ", i);
});

print("Parallel.workers() = ", Parallel.workers());
```

And `examples/parallel/parallel_reduce.adesh`:

```adesh
import Parallel;
import Simd;

let data = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0,
            9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0];

let sum = Parallel.sum(data);
let product = Parallel.reduce(data, 1.0, fn(acc, x) {
    return acc * x;
});
```

The `Parallel` and `Simd` imports resolve inside the interpreter (`src/execution/runtime_core/interpreter_core.rs` handles `Simd`, `std:Simd`, `simd`, and `Parallel` paths) so the modules bind without file-system lookup.

`src/ir/parallel/` mirrors the SIMD IR for loops. `analysis.rs` produces an `IterationIndependence` verdict from the body's read/write variable sets and side effects, and offers borrow-splitting helpers for disjoint ranges. `transform.rs` turns an independent loop into `WorkChunk`s sized by `cost_model.rs` (`min_parallel_iterations` 256, `min_chunk_size` 64, thread spawn cost 5000, steal cost 100), choosing `Sequential`, `StaticChunks`, `WorkStealing`, or `NestedFlatten` for nested parallelism. `Parallel.reduce` on the scheduler side uses chunk-local folds plus a sequential tree combine.

## Which backends exploit SIMD and parallelism

- **Interpreter** runs the `Simd` module and element-wise operators through `src/runtime/simd/ops.rs`, so every program gets the lane-aware fast paths and scalar remainders without compilation.
- **JIT** has type-specialized array operations in `src/backends/jit/array_ops/mod.rs`: baseline-tier guards on element type and array kind with deoptimization back to the interpreter, bounds-check elimination when provably safe, and direct access patterns per element size (i32 scaling by 4, for example). This is array specialization rather than lane-level vector emission; the architecture-neutral `SimdInst` blocks are the intended lowering input.
- **AOT (Cranelift)** is the documented target for the SIMD IR (`src/ir/simd/mod.rs`: "lowered to native vector instructions via Cranelift/LLVM backends"), and `--emit-asm` exists to inspect what the native backends produce.
- **GPU compute** covers a different axis: the MLIR GPU pipeline lowers loops to device kernels (see [GPU compute](features--gpu-compute)).

Zero-overhead claims are tested: `is_parallel_runtime_active` in `src/runtime/scheduler/mod.rs` lets `test_zero_overhead_when_unused` in `tests/simd_parallel_tests.rs` assert the scheduler never initialized for scalar code, and `test_differential_add_scalar_vs_simd_path` checks the SIMD path against the scalar path.

## Tests

`tests/simd_parallel_tests.rs` covers four layers in one suite:

- Type parsing: `vec4<f32>` and `Simd<f64, 8>` annotations, `SimdValue` arithmetic/mul/reduce/fma.
- Runtime ops: element-wise add/mul/sub/div, scalar broadcasting both sides, sum/mean/dot, fused mul-add and fused sqrt mul-add, empty arrays, single elements, and non-multiple-of-lane lengths.
- Cost and vectorization: small loops stay scalar, large loops choose parallel+SIMD, `AutoVectorizer` emits blocks, independent vs dependent loops, disjoint-range borrow splitting, and large-loop chunk transformation.
- Execution: `parallel_for` through the scheduler and the zero-overhead check.

`cargo test --test simd_parallel_tests` runs them. The thread-level tests for the underlying scheduler are listed in [Async and concurrency](features--async-concurrency).

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/ir/simd/mod.rs` | SIMD IR module root; architecture-neutral layer and target overview |
| `src/ir/simd/types.rs` | `SimdElement`, `SimdType`, `SimdIsa` lane maximums, annotation parsing |
| `src/ir/simd/instructions.rs` | `SimdInst` instruction set, `SimdBlock`, `SimdFunction` |
| `src/ir/simd/vectorize.rs` | `AutoVectorizer` pass producing SimdBlock plus remainder |
| `src/ir/simd/cost_model.rs` | Scalar/Simd/Parallel/ParallelSimd strategy selection |
| `src/ir/simd/lowering.rs` | `detect_host_isa` and width validation |
| `src/ir/simd/analysis.rs` | Loop candidate analysis and rejection reasons |
| `src/ir/parallel/analysis.rs` | `IterationIndependence` checks, borrow splitting |
| `src/ir/parallel/transform.rs` | `ParallelTransformer`, `WorkChunk` production |
| `src/ir/parallel/cost_model.rs` | `ParallelStrategy` selection and chunk sizing |
| `src/runtime/simd/ops.rs` | Element-wise array fast paths with lane chunking and scalar remainder |
| `src/runtime/simd/cpu_features.rs` | Cached CPU feature detection and lane counts |
| `src/runtime/simd/fusion.rs` | Fused multiply-add and sqrt-multiply-add |
| `src/runtime/simd/broadcast.rs` | Broadcast mode detection for array/scalar operands |
| `src/runtime/simd/value.rs` | `SimdValue` runtime vector value and reductions |
| `src/runtime/stdlib_src/simd/mod.rs` | The `Simd` language module and its methods |
| `src/runtime/stdlib_src/concurrency/parallel_ops.rs` | The `Parallel` language module (forEach, map, reduce, sum, workers) |
| `src/runtime/scheduler/mod.rs` | Lazy global work-stealing scheduler, `parallel_for` / `parallel_reduce` |
| `src/backends/jit/array_ops/mod.rs` | Baseline JIT type-specialized array access with deoptimization |
| `tests/simd_parallel_tests.rs` | Cross-layer SIMD and parallel test suite |
| `examples/simd/`, `examples/parallel/` | Working examples and the parallel README guide |

## Entry points for modification

**Adding a Simd method.** Implement the kernel in `src/runtime/simd/ops.rs` (following the lane-chunk pattern), expose it in `src/runtime/stdlib_src/simd/mod.rs` both as a namespace function and on the `Simd.vector` instance, and add coverage in `tests/simd_parallel_tests.rs`. If the operation has an IR representation, add the `SimdInst` variant in `src/ir/simd/instructions.rs` and the `VectorOp` arm in `src/ir/simd/vectorize.rs`.

**Changing when loops vectorize or parallelize.** The thresholds live in `src/ir/simd/cost_model.rs` (8/1024 minimum iterations) and `src/ir/parallel/cost_model.rs` (256 iterations, 64 chunk minimum), with the scheduler's matching execution thresholds in `src/runtime/scheduler/worker.rs` and `src/runtime/stdlib_src/concurrency/parallel_ops.rs`. Keep the tests in step: `test_cost_model_small_loop_scalar` and `test_cost_model_large_loop_parallel_simd` pin the current behavior.

**Emitting native vector code from the IR.** `SimdLowerer::lower_one` in `src/ir/simd/lowering.rs` currently validates support rather than emitting; wiring `SimdInst` blocks into the Cranelift lowering (JIT in `src/backends/jit/`, AOT in `src/backends/aot/`) is the path to real AVX/NEON instruction selection, with `detect_host_isa` and `CpuFeatures` as the dispatch guards.

**A new parallel pattern.** Add the analysis verdict in `src/ir/parallel/analysis.rs`, the chunking in `src/ir/parallel/transform.rs`, the scheduler execution in `src/runtime/scheduler/`, and the language binding in `src/runtime/stdlib_src/concurrency/parallel_ops.rs`.

## Related pages

- [GPU compute](features--gpu-compute) - the MLIR device pipeline for the same data-parallel workloads on GPUs
- [Intermediate representations](systems--intermediate-representations) - HIR/MIR/VIR/LIR, where the SIMD and parallel IR layers attach
- [Async and concurrency](features--async-concurrency) - the thread module and scheduler internals shared with parallel execution
- [Execution backends](features--execution-backends) - which backend runs which fast path
- [Type system](systems--type-system) - the fixed-width numeric types that feed `SimdElement`
- [Testing infrastructure](systems--testing-infrastructure) - the SIMD and parallel suites
