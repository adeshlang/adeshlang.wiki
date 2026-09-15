# Type system

AdeshLang is statically typed: every program is checked against the `Ty` type model before any backend runs, in a pass that collects signatures, aliases, and struct shapes, then walks statements and expressions with flow-sensitive narrowing. The `src/typesystem/` module holds that checker together with the supporting machinery the language and runtime need: memory layouts, Send/Sync trait checking, vtables for interface dispatch, visibility rules, reference validation, array representations, and the optimized runtime value type.

## The type model

`Ty` in `src/typesystem/checker/mod.rs` is the single vocabulary every component shares. Its variants cover:

- Primitives: `Int` (renders as `i32`), `Float` (`f64`), `Bool`, `Char`, `Str`, plus the fixed-width numerics `U8`/`U16`/`U32`/`U64`/`U128`, `I8`/`I16`/`I32`/`I64`/`I128`, and `F32`/`F64Ty`, matching the surface language's `u8`-`u128`, `i8`-`i128`, `f32`/`f64` from `docs/type-system-guide.md`.
- Special types: `Null`, `Void`, `Never`, and the gradual-typing escapes `Any` and `Unknown` (the checker module doc calls itself "Minimal gradual-typing model").
- Pointers: `Ptr` (raw), `PtrOwning` (must be freed, move-only), `PtrShared` (read-only, copyable), `PtrMut` (unique mutable, non-copyable).
- Composites: `Array`, `Map`, `Tuple`, `Record` with required and optional fields, `Union`, and `Nullable` as sugar for `Union(T, Null)`, the `T?` form.
- Nominal and algebraic types: `Class`, `Struct`, `Interface`, `Enum`, plus `OptionTy` and `ResultTy` for the `Option<T>`/`Result<T,E>` sum types.
- Generics: `GenericParam` for a type variable and `GenericInstance { name, args }` for a concrete instantiation, alongside `Func { params, ret }` for function types.

The same file provides the three operations the rest of the system leans on: `union_merge` (flattening and deduplicating unions), `is_subtype` (covering arrays, maps, records, and function types, with parameters contravariant and returns covariant per the module doc), and `narrow_on_null` for null-check refinement.

Type aliases come in two forms, both collected by the checker: simple aliases resolve to record-shaped `Ty` values at collection time, while generic aliases are kept as declarations and instantiated with concrete arguments during checking.

## The checking pipeline

`check_module` / `check_module_in` in `src/typesystem/type_system/entry.rs` is the single entry point, and the module doc describes it as "a conservative, lightweight pass" that collects signatures, supports aliases and generic alias instantiation, checks callsites and returns against annotations, and performs flow-sensitive narrowing. The stages:

1. Lex and parse the source (`Lexer`, `Parser` from `src/parsing/`), attaching the file path to diagnostics for clickable locations.
2. `collect_sigs` gathers per-function parameter annotations, generic type-parameter names, and return-type annotations.
3. Custom type names (classes, interfaces, enums) are collected as aliases, simple aliases resolve to `Record` types or fail with a `LangError` naming the unknown field type, and generic aliases are stored for instantiation. Struct declarations, including ones nested in functions and blocks, are collected as closed record types.
4. `check_stmt_types` walks each statement, calling `infer_expr_type` on expressions and comparing inferred types against annotations via `expr_matches_expected_type`. Literal fitting is precise: `numeric_literal_fits_expected` checks that an unsuffixed literal is integral and inside the range of the annotated type, `f32` accepts representable floats with allowed precision narrowing, and `U64`/`U128` reject negatives.
5. Inference rules live in `expression_inference.rs`: `numeric_result_type` makes `Int` adapt to whatever it meets, widens `F32` to `F64`, and otherwise picks the wider type; `array_broadcast_binary` infers element-wise array arithmetic including scalar broadcasting.
6. Narrowing (`narrowing.rs`) refines the environment as checking walks branches: `apply_narrowing_to_env` applies null and simple condition refinements to the positive and negative branches, and `remove_choice` strips a single alternative from a union. `environment.rs` holds the variable lookup the narrowing mutates.
7. `resolution.rs` resolves type names to `Ty` (`type_from_name`, `resolve_type_name`) and instantiates generics (`resolve_type`), mapping `Array<T>`/`List<T>` to `Ty::Array`, `Map<K,V>`/`Dict<K,V>` to `Ty::Map`, `Set<T>` to a `GenericInstance`, with a thread-local `ACTIVE_EXPANSIONS` set to break recursive alias expansion.

```mermaid
flowchart TD
    SRC[Source text] --> LP[Lex and parse<br/>src/parsing]
    LP --> SIG[collect_sigs<br/>signatures, generics, returns]
    LP --> AL[Collect aliases and structs<br/>simple to Record, generic kept]
    SIG --> CHK[check_stmt_types<br/>src/typesystem/type_system/statement_checking.rs]
    AL --> CHK
    CHK --> INF[infer_expr_type<br/>expression_inference.rs]
    INF --> NAR[apply_narrowing_to_env<br/>narrowing.rs]
    NAR --> ENV[Environment lookup<br/>environment.rs]
    CHK --> MATCH[expr_matches_expected_type<br/>annotation agreement]
    MATCH --> RES[resolve_type / type_from_name<br/>resolution.rs]
    RES --> OK[Module type-checks]
    CHK -. LangError with file:line:col .-> ERR[Type error diagnostics]
```

## Layouts

`src/typesystem/layouts/` computes how types sit in memory. `type_layout.rs` is the layout engine behind the language's `sizeof()` and `alignof()` intrinsics (per its module doc): primitives have fixed widths (u8=1, u16=2, u32=4, u64=8, u128=16, f32=4, f64=8), `Bool` is 1 byte, `Char` is 4 bytes (UTF-32), `Str` is treated as a 24-byte heap reference (pointer, length, capacity), pointers are 8 bytes on 64-bit, `Void`/`Never` are zero-sized, and `Any`/`Unknown`/`Null` are refused rather than guessed ("No unknowns: all types must have deterministic layouts"). Structs align fields with padding, arrays multiply element size by count, and sum types size themselves from their largest variant.

`field_layout.rs` is the offset half of the same effort: it computes each field's byte offset at class-definition time so instances store fields in a `Vec<u8>` accessed by offset arithmetic instead of a `HashMap`. The module doc calls this "the heart of the memory optimization" and documents the algorithm: pad to each field's alignment, place, advance, then round the total to the maximum alignment seen.

## Traits and vtables

`src/typesystem/traits/mod.rs` is the compile-time marker-trait checker: `TraitId` is `Send` or `Sync`, `TraitImpl` records auto versus explicit and whether the impl was `unsafe`, and `TraitChecker` auto-implements both traits for all primitive and atomic types (`AtomicBool`, `AtomicI8`, and the rest), honors negative impls, and exposes `analyze_module(&HirModule)` for whole-module checks. The safety pipeline consumes it: both `src/parsing/unified_safety_pass.rs` (the concurrency phase) and `src/parsing/compile_time_memory_safety/mod.rs` hold a `TraitChecker` for data-race prevention, so Send/Sync enforcement is part of [Memory safety](systems--memory-safety).

`src/typesystem/vtable/mod.rs` lays the groundwork for interface dispatch: `VTableEntry` keys methods by name and arity and points at an implementation index, `VTable` belongs to a (class type, interface type) pair, `VTableCache` caches recent lookups for repeated dispatch, and `InterfaceObject` is a fat pointer pairing a data pointer with its vtable pointer and actual type id for downcasting. Its module doc marks the status plainly: foundation laid, ready for Phase 2 (interface implementation) integration, so dynamic dispatch through these types is not yet the default execution path.

## Visibility, references, safeguards

`src/typesystem/visibility/mod.rs` enforces `public`/`protected`/`private` on class members: `AccessContext` carries the accessing class, its hierarchy for protected checks, and whether access happens inside a method, and `VisibilityError` reports the member, its visibility, and the defining class. `src/typesystem/references/mod.rs` validates safe references on HIR: `SafeRefValidator` tracks initialized and borrowed variables through a `PlaceTracker` (from `src/parsing/safety_hir_adapter.rs`) and reports `DanglingReference`, `UninitializedReference`, and `InvalidBorrow`. `src/typesystem/safeguards/mod.rs` is the validation utility box for the standard library: array and slice bounds checking (with negative indexing), string operation validation, path sanitization for the `fs` module, URL validation for `http`, and numeric input checks.

## Type info, arrays, and the optimized value

Three files support the runtime side of the type system:

- `src/typesystem/type_info.rs` is the unified OOP metadata foundation: `TypeId` for fast comparisons, `TypeInfo` for methods, fields, and inheritance, `FieldInfo` carrying per-field offset, size, align, and visibility, and `TypeRegistry` as the central per-runtime repository. The module doc records the motivation: replacing `UserInstance { fields: HashMap }` (40+ bytes overhead) with `UserInstance { data: Vec<u8>, layout }` (8-16 bytes), a claimed 75% memory reduction and 10-100x faster field access.
- `src/typesystem/array_types.rs` is the multi-tier array system: `RawArray` (fixed-size, zero metadata overhead), `SSOArray` (small-size optimization, inline storage up to 24 bytes), `CompactArray` (u16 length/capacity for up to 65,535 elements), `DynArray` (full dynamic arrays), and `ArenaArray` (index-based references for arena allocation). `ArrayElementType` specializes representation by element size class (byte, short, word, long, extended, any), and the layout philosophy is metadata-before-data with tagged pointers.
- `src/typesystem/value_optimized.rs` is the compact runtime `Value`: small variants (`Number`, `Bool`, `Char`, `Null`) are inline, large variants are boxed or `Arc`-shared (interned `Arc<str>` strings, `Arc<StringMap>` objects, boxed arrays and tuples), keeping the enum around 16 bytes for cache-friendly interpretation. It also defines `BorrowHandle`, which the interpreter core uses for runtime ownership checks (`src/execution/runtime_core/interpreter_core.rs`), and `src/backends/interpreter_backend/engine.rs` runs on this `Value`. This is the boxed-enum strategy; the separate 8-byte NaN-boxed representation in `src/runtime/nanvalue.rs` is covered on the [Execution engine](systems--execution-engine) page.

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `Ty` | `src/typesystem/checker/mod.rs` | The type vocabulary: primitives, fixed-width numerics, pointers, composites, nominal types, generics |
| `union_merge` / `is_subtype` / `narrow_on_null` | `src/typesystem/checker/mod.rs` | Union flattening, structural subtyping with function variance, null narrowing |
| `check_module_in` | `src/typesystem/type_system/entry.rs` | The checking entry point: signature and alias collection, then statement and expression checking |
| `collect_sigs` | `src/typesystem/type_system/entry.rs` | Function signature, generic, and return-type collection shared with the semantic engine |
| `infer_expr_type` | `src/typesystem/type_system/expression_inference.rs` | Expression inference with numeric promotion and array broadcasting |
| `check_stmt_types` / `expr_matches_expected_type` | `src/typesystem/type_system/statement_checking.rs` | Statement walking and annotation agreement, with literal range fitting |
| `apply_narrowing_to_env` / `remove_choice` | `src/typesystem/type_system/narrowing.rs` | Flow-sensitive refinement on branches |
| `resolve_type` / `type_from_name` | `src/typesystem/type_system/resolution.rs` | Name resolution and generic instantiation (Array, Map, Set, aliases) |
| `TypeLayout` / `compute_layout` | `src/typesystem/layouts/type_layout.rs` | `sizeof()`/`alignof()` engine with deterministic rules |
| `FieldLayout` | `src/typesystem/layouts/field_layout.rs` | Field offset computation for `Vec<u8>` instance storage |
| `TraitChecker` / `TraitId` | `src/typesystem/traits/mod.rs` | Send/Sync marker-trait checking with auto and negative impls |
| `VTable` / `VTableCache` / `InterfaceObject` | `src/typesystem/vtable/mod.rs` | Interface dispatch foundation: fat pointers and cached method lookup |
| `SafeRefValidator` | `src/typesystem/references/mod.rs` | Dangling, uninitialized, and invalid-borrow reference checks on HIR |
| `TypeId` / `TypeInfo` / `TypeRegistry` | `src/typesystem/type_info.rs` | Runtime type metadata for offset-based instance access |
| `Value` / `BorrowHandle` | `src/typesystem/value_optimized.rs` | Compact runtime value representation and runtime borrow tracking |

## Key source files

| File | Purpose |
| --- | --- |
| `src/typesystem/mod.rs` | Module facade re-exporting every component (with `#![allow(ambiguous_glob_reexports)]`) |
| `src/typesystem/checker/mod.rs` | `Ty` model, union merging, subtyping, null narrowing |
| `src/typesystem/type_system/entry.rs` | `check_module` / `check_module_in`, signature and alias collection |
| `src/typesystem/type_system/statement_checking.rs` | Statement type checking and literal range validation |
| `src/typesystem/type_system/expression_inference.rs` | Expression inference (the checker's largest file) |
| `src/typesystem/type_system/resolution.rs` | Type-name resolution and generic instantiation |
| `src/typesystem/type_system/narrowing.rs` | Flow-sensitive type refinement |
| `src/typesystem/type_system/environment.rs` | Variable environment for lookup and narrowing |
| `src/typesystem/layouts/type_layout.rs` | Type layout engine for `sizeof`/`alignof` |
| `src/typesystem/layouts/field_layout.rs` | Field offset computation for direct instance access |
| `src/typesystem/traits/mod.rs` | Send/Sync trait checking |
| `src/typesystem/vtable/mod.rs` | VTable and fat-pointer interface dispatch foundation |
| `src/typesystem/visibility/mod.rs` | public/protected/private enforcement with access context |
| `src/typesystem/references/mod.rs` | Safe-reference validation on HIR |
| `src/typesystem/safeguards/mod.rs` | Bounds, string, path, and URL validation helpers for stdlib |
| `src/typesystem/type_info.rs` | TypeId, TypeInfo, FieldInfo, TypeRegistry |
| `src/typesystem/array_types.rs` | RawArray/SSOArray/CompactArray/DynArray/ArenaArray representations |
| `src/typesystem/value_optimized.rs` | Optimized runtime `Value` and `BorrowHandle` |
| `src/types/mod.rs` | 196-byte backward-compatibility shim re-exporting `crate::typesystem::*`; several files still import through `crate::types` |
| `docs/type-system-guide.md` | User-facing guide to the language's types, inference, generics, and traits |

## Integration points

- Every JIT, VM, and native run passes through `ensure_type_check` in `src/cli/backends.rs`, which calls `check_module_in` (through the `crate::types` shim) and turns failures into `type error:` messages before execution.
- `adesh check` runs the same `check_module_in` from `src/main.rs` alongside semantic indexing and safety validation.
- ALS calls `check_module_in` per document inside `compute_diagnostics_semantic` (`als/src/diagnostics.rs`), converting `LangError` values into LSP diagnostics; the [Semantics](systems--semantics) engine reuses `collect_sigs`, `infer_expr_type`, and the resolution helpers for its index.
- `TraitChecker` is embedded in the unified safety pass and the integrated compile-time memory safety analyzer, tying type-system rules into the memory-safety verdict.
- `value_optimized::Value` and `BorrowHandle` are consumed by the interpreter backend (`src/backends/interpreter_backend/engine.rs`) and the runtime core (`src/execution/runtime_core/interpreter_core.rs`); see [Execution engine](systems--execution-engine).
- Generic type checking for the language surface (classes, inheritance, interfaces) is documented at length in `docs/OOP_AND_TYPE_SYSTEM.md`, and the OOP feature page covers how these pieces meet the surface syntax; see the [language surface](features--language-surface) and [OOP](features--oop) pages.

## Entry points for modification

- To add a new primitive or composite type, extend `Ty` in `src/typesystem/checker/mod.rs` (including its `Display`), then teach the layout engine (`src/typesystem/layouts/type_layout.rs`) its size and alignment, since unlayoutable types are errors by design.
- To change checking behavior, work in `src/typesystem/type_system/`: new inference rules go in `expression_inference.rs`, new statement forms in `statement_checking.rs`, new name-resolution rules in `resolution.rs`, and new flow refinements in `narrowing.rs`. `entry.rs` only orchestrates.
- To relax or tighten annotation strictness, adjust `expr_matches_expected_type` and `numeric_literal_fits_expected_type` in `statement_checking.rs`.
- To add a trait, extend `TraitId` and `TraitChecker` in `src/typesystem/traits/mod.rs`; concurrency-relevant traits must also be taught to the unified safety pass in `src/parsing/unified_safety_pass.rs`.
- To wire up interface dispatch, the vtable foundation in `src/typesystem/vtable/mod.rs` is the intended integration point; its module doc tracks the remaining Phase 2 work.
- To change runtime value representation, edit `src/typesystem/value_optimized.rs`, and remember the interpreter's `BorrowHandle` users (`src/execution/runtime_core/interpreter_core.rs`, `src/parsing/ast.rs`) plus the separate NaN-boxed path in `src/runtime/nanvalue.rs`.
- When touching this module, note the `crate::types` shim (`src/types/mod.rs`): new items are reachable through both paths, but imports should move toward `crate::typesystem`.
