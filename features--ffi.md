# FFI

AdeshLang interoperates with native code in both directions. Adesh calls foreign functions through `extern "ABI"` declarations and `$cImport("header.h")` header imports, resolved at runtime from shared libraries and dispatched through libffi. Foreign code calls Adesh through `export fn` declarations compiled by `adl`-style AOT to object files with emitted C headers, and through the C ABI the `adeshlang` crate itself exports (ARC bridge plus AOT runtime bridge). The FFI boundary is explicit: a compile-time safety checker rejects Adesh-specific types from crossing it.

The consolidated documentation is `docs/ffi-guide.md`; examples live in `examples/ffi/` with a top-level `Makefile` that compiles and links both directions.

## Calling C from Adesh

### Declaring foreign functions

Three AST node types in `src/parsing/ast.rs` carry the declarations: `ExternFunction(ExternFunctionDecl)` for single imports, `ExternBlock { abi, functions }` for blocks, and `HeaderImport { path }` for parsed headers. `ExternFunctionDecl` records the symbol name, parameter name/type pairs, return type, and the ABI string.

From `examples/ffi/libc_strlen/libc_strlen.adesh`:

```adesh
// Example: Call C's strlen function from libc
// Demonstrates basic FFI with string parameter

extern "C" fn strlen(s: ptr<u8>) -> usize;

fn main() {
    let text = "Hello, FFI!";
    let len = strlen(text);
    print("Length of '");
    print(text);
    print("': ");
    print(len);
    print("\n");
}

// To run:
// adesh run libc_strlen.adesh
// No additional flags needed on Unix (libc is automatically loaded)
// On Windows, may need: adesh run libc_strlen.adesh -l msvcrt
```

And a block import from `examples/ffi/math_functions/math_functions.adesh`:

```adesh
extern "C" {
    fn sqrt(x: f64) -> f64;
    fn pow(base: f64, exp: f64) -> f64;
    fn sin(x: f64) -> f64;
    fn cos(x: f64) -> f64;
}
```

`AbiType` in `src/backends/common/ffi/import.rs` accepts the strings `C`, `Rust`, `Go`, `SysV`, `Windows`, `Wasm`, and `Adesh`; `is_valid_for_platform` rejects, for example, `SysV` on Windows. `AdeshType` maps annotations to FFI types: the fixed-width integers including i128/u128, f32/f64, bool, `ptr<T>`, `void*`/`ptr<void>`, and `string`/`ptr<u8>`/`char*` as the same string type. Strings convert to null-terminated UTF-8 buffers for C-like ABIs, and returned C strings are treated as `ptr<u8>` and not freed by Adesh.

### Header imports with `$cImport`

A header import lexes as `TokenKind::CImport` (`src/parsing/lexer.rs` recognizes `$cImport`, and the parser expects `$cImport("path")` in `src/parsing/parser/declarations.rs`); the AST comment calls the same directive `@cImport`, which is the spelling used throughout `docs/ffi-guide.md`. The runtime form is the dollar spelling, as in `examples/ffi/mylib/example6_cimport.adesh`:

```adesh
// Example 6: Comprehensive FFI Demo
// Demonstrates using $cImport for automatic header parsing

$cImport("mylib.h")

fn main() {
    print("  10 + 5 = ");
    print(add_int(10, 5));
    print("  sqrt(81.0) = ");
    print(square_root(81.0));
    print("  7! = ");
    print(factorial(7));
}

// To run: adesh run example6_cimport.adesh -L . -l mylib
```

`parse_c_header` in `src/backends/common/ffi/c_header_parser.rs` reads the header, strips comments, normalizes multi-line declarations, skips preprocessor directives, typedefs, structs, enums, and unions, and converts each `<ret> name(params);` line into an `ExternFunctionDecl` using the C-to-Adesh type mapping (int8_t to i8, double to f64, char* to ptr<u8>, and so on). It is a simplified parser; the module docs recommend bindgen-style preprocessing or manual extern declarations for complex headers. The Cranelift JIT and AOT paths pre-process the directive into extern declarations before compilation (`src/backends/jit/cranelift/cranelift_impl/api.rs`, `src/backends/aot/cranelift_impl/helpers.rs`), and the CLI flag `--import <header>` is the command-line equivalent, landing in `RuntimeConfig.ffi_imports`.

### Resolution and dispatch

`src/backends/common/ffi/import.rs` holds the machinery:

- `FfiRegistry` keeps resolved `ForeignFunction` entries (name, ABI, raw pointer, signature) in an `FxHashMap`, plus library handles, search paths, and link libraries, behind a `Lazy<Arc<Mutex<FfiRegistry>>>` so any thread (JIT compiler threads, user threads, background tasks) can register and look up safely.
- `register_extern_function` inserts declarations; `lookup_function_or_error` fetches them at call sites.
- Library loading uses `libloading::Library::new` on Linux/macOS (handles are leaked to stay loaded), Windows calls into the current process via `libloading::os::windows::Library::this()` for symbols already linked into the executable, and a raw `dlopen`/`LoadLibrary` fallback covers platforms without the libloading path. `resolve_symbol` tries platform extension variants for library names.
- `default_system_libs` preloads the C runtime per OS: `msvcrt.dll` and `ucrtbase.dll` on Windows, `libc.so.6` and `libm.so.6` on Linux/Android, `libSystem.B.dylib` on macOS. That is why the libc examples run without flags on Unix.
- `call_foreign` performs the actual dispatch: argument count and type checks, `AdeshType` to libffi `Type` conversion, argument marshalling, a `Cif::new` call frame, and `CodePtr::from_ptr` invocation, converting each return type back into an Adesh `Value`.

```mermaid
flowchart TD
    src["extern \"C\" fn sqrt(x: f64) -> f64;"] --> parse["Parser: ExternFunctionDecl<br/>(name, params, ret, abi)"]
    hdr["$cImport(\"mylib.h\") or --import"] --> chp["c_header_parser::parse_c_header"]
    chp -->|"Emitted declarations"| parse
    parse --> reg["register_extern_function -><br/>FfiRegistry (Arc<Mutex>, FxHashMap)"]
    cli["CLI: -L / -l / --wasm / --ffi-debug<br/>RuntimeConfig.ffi_* fields"] --> reg
    modules["adl_modules/ auto-discovery<br/>src/cli/config.rs"] --> reg
    reg --> resolve["Symbol resolution:<br/>default system libs, libloading, current process,<br/>dlopen fallback, search paths"]
    call["Adesh call: sqrt(16.0)"] --> lookup["lookup_function_or_error"]
    lookup --> cif["libffi Cif from AdeshType mapping<br/>+ argument marshalling"]
    resolve --> cif
    cif --> dispatch["call_foreign: CodePtr dispatch<br/>return value marshalled to Value"]
    debug["--ffi-debug: set_debug(true)<br/>resolution and call tracing"] -.-> resolve
    debug -.-> dispatch
```

The configuration lives in `RuntimeConfig` (`src/toolchain/config/mod.rs`): `ffi_debug` (verbose FFI resolution and call logging, wired to `--ffi-debug` in `src/toolchain/cli/args.rs` and `set_debug` at startup in `src/cli/config.rs`), `ffi_imports`, `wasm_modules`, `lib_paths` (`-L`), and `link_libs` (`-l`). `apply_ffi_cli_config` in `src/cli/config.rs` also reads the project `adesh.adl`, auto-loads any `project_libs`, and walks `adl_modules/` registering each dependency's `bin`, `lib`, `target/release`, `target/debug`, `build`, and `src` subdirectories as FFI search paths (see [Package management](features--package-management)). WASM imports are declared `extern "Wasm"` and limited to i32/i64/f32/f64, loaded from modules passed with `--wasm`.

### FFI safety

`src/backends/common/ffi/safety.rs` validates the boundary at compile time. `FfiSafetyChecker` reports five error classes: ARC reference-counted types crossing the boundary (use raw pointers or manual counting), borrow types crossing (Adesh borrow semantics do not map to C), structs without C representation, invalid calling conventions, and implicit ownership transfers. The runtime ABI versioning layer (`CallingConvention`, `StructLayout`, `TypeRepr` from `src/runtime/abi/versioning`) backs the same checks, and `src/backends/common/ffi/rust_interop.rs` covers the Rust-ABI case. The boundary is deliberately unsafe in the Rust sense: calls into arbitrary native code are trusted to the same degree as the libraries the user links, which is why the checker refuses to pass memory-safe Adesh types across it (see [Security](security)).

## Calling Adesh from C

### AOT object files and emitted headers

Functions marked `export fn` in a source file compile to native symbols with C-compatible signatures. The flow, demonstrated by `examples/ffi/Makefile`, is:

```
adesh compile-aot math_lib.adesh math_lib.o -c --emit-header math_lib.h
gcc test_math.c math_lib.o -o test_math.exe
```

From `examples/ffi/math_lib/math_lib.adesh`:

```adesh
export fn add(a: i64, b: i64): i64 {
    return a + b;
}

export fn divide(a: i64, b: i64): i64 {
    return a / b;
}

export fn factorial(n: i64): i64 {
    let result: i64;
    result = 1;
    let i: i64;
    i = 2;
    while i <= n {
        result = result * i;
        i = i + 1;
    }
    return result;
}

export fn add_floats(a: f64, b: f64): f64 {
    let result: f64;
    result = a + b;
    return result;
}
```

`--emit-header` produces a plain C header, `examples/ffi/math_lib/math_lib.h`:

```c
#ifndef ADESH_EXPORTS_H
#define ADESH_EXPORTS_H

#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>

#ifdef __cplusplus
extern "C" {
#endif

/* Exported Functions */

int64_t add(int64_t a, int64_t b);

int64_t factorial(int64_t n);

double add_floats(double a, double b);

#ifdef __cplusplus
}
#endif

#endif /* ADESH_EXPORTS_H */
```

and `examples/ffi/math_lib/test_math.c` links and calls it directly:

```c
#include <stdio.h>
#include <stdint.h>
#include "math_lib.h"

int main() {
    printf("add(10, 20) = %ld\n", add(10, 20));
    printf("power(2, 10) = %ld\n", power(2, 10));
    printf("add_floats(3.14, 2.86) = %.2f\n", add_floats(3.14, 2.86));
    return 0;
}
```

The same object files link into Rust programs; `examples/ffi/use_from_rust/use_from_rust.rs` declares the symbols in an `extern "C"` block and links with `rustc ... -C link-arg=math_lib.o -C link-arg=advanced_math.o`. The Makefile builds five such libraries (math, string utils, crypto, advanced math, concurrent demo) plus the multi-ABI and custom-library examples in the other `examples/ffi/` subdirectories.

### The crate-level C ABI

The `adeshlang` crate is built as `crate-type = ["staticlib", "cdylib", "rlib"]` (`Cargo.toml`), so the Rust runtime itself can be linked into foreign binaries. `src/lib.rs` re-exports two families of `extern "C"` functions:

- The ARC bridge, implemented in `src/execution/runtime_core/interpreter/arc_bridge.rs`: `adesh_rt_arc_new`, `adesh_rt_arc_clone`, `adesh_rt_arc_drop`, `adesh_rt_arc_get`, `adesh_rt_arc_set`, `adesh_rt_arc_strong_count`, `adesh_rt_arc_weak_count`, `adesh_rt_weak_new`, `adesh_rt_weak_drop`, and `adesh_rt_assert_heap_allowed` (the heap-allocation guard used by embedded builds). AOT-compiled code calls these to manage reference-counted values with the same semantics as interpreted code (see [Memory management](systems--memory-management)).
- The AOT runtime bridge, implemented in `src/backends/aot/runtime_bridge.rs`: `aot_store_value`, `aot_get_value`, `aot_free_handle`, and `aot_print_with_options`, plus handle-based helpers such as `aot_set_field`, `aot_get_field`, `aot_make_u8` through `aot_make_u64`, and `aot_wrap_ptr`. These bridge Cranelift-generated code back into the Rust runtime for composite values: a thread-local handle table (`FastMap<u64, RuntimeValue>`) stores arrays, objects, and strings that native code creates or prints.

For programs that do not link the Rust static library, `lib/adesh_aot_runtime.c` plus `lib/Makefile` build `libadesh_aot_runtime.a` (and a debug variant with `-DVYOM_DEBUG_MEMORY`) providing RAII-based allocation tracking for AOT binaries: a `RuntimeAllocationMetadata` struct (id, size, elem_size, scope_id, source location, freed flag) and, in debug builds, a global allocation table capped at 10,000 records. The header comment shows the link line: `gcc main.o -L. -ladesh_aot_runtime -o main`.

## Tests

`tests/abi_ffi_integration.rs` covers the boundary contracts without needing external libraries: ABI version construction, forward/backward compatibility, and major-incompatibility rejection; calling convention names and equality; ABI attributes and `extern "C"` defaults; struct layout equality and `TypeRepr` defaults (including packed layouts); and the `FfiSafetyChecker` matrix (ARC boundary, borrow and mutable borrow boundaries, non-C-repr structs, invalid conventions, implicit ownership transfer, multi-error reporting, and the C-repr struct acceptance case). It also exercises the Rust interop layer and the FFI drop handler's ownership behavior.

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/backends/common/ffi/mod.rs` | FFI module root: generation, import handling, C header parsing, safety, Rust interop |
| `src/backends/common/ffi/import.rs` | `FfiRegistry`, ABI and type mapping, library loading (libloading, dlopen), libffi dispatch in `call_foreign` |
| `src/backends/common/ffi/c_header_parser.rs` | `$cImport` header parsing into `ExternFunctionDecl` |
| `src/backends/common/ffi/generator.rs` | C type model and header/binding generation for exports |
| `src/backends/common/ffi/safety.rs` | `FfiSafetyChecker` boundary validation |
| `src/backends/common/ffi/rust_interop.rs` | Rust ABI interop helpers |
| `src/parsing/ast.rs` | `ExternFunctionDecl`, `ExternBlock`, `HeaderImport` nodes |
| `src/parsing/lexer.rs` | `$cImport` token |
| `src/parsing/parser/declarations.rs` | `$cImport("path")` parsing |
| `src/toolchain/config/mod.rs` | `RuntimeConfig` FFI fields: `ffi_debug`, `ffi_imports`, `wasm_modules`, `lib_paths`, `link_libs` |
| `src/toolchain/cli/args.rs` | `-L`, `-l`, `--import`, `--wasm`, `--ffi-debug` flags |
| `src/cli/config.rs` | `apply_ffi_cli_config`: registry setup plus `adl_modules` discovery |
| `src/execution/runtime_core/interpreter/arc_bridge.rs` | `adesh_rt_arc_*` C ABI for ARC from AOT code |
| `src/backends/aot/runtime_bridge.rs` | `aot_*` C ABI bridging Cranelift code to the Rust runtime |
| `src/backends/jit/cranelift/cranelift_impl/api.rs` | `@cImport` expansion and extern binding in the JIT |
| `src/backends/aot/cranelift_impl/helpers.rs` | `@cImport` expansion and extern emission in AOT |
| `src/lib.rs` | Re-exports of the C ABI functions |
| `lib/adesh_aot_runtime.c`, `lib/Makefile` | Standalone C runtime library for AOT binaries |
| `tests/abi_ffi_integration.rs` | ABI versioning, calling conventions, safety checker tests |
| `examples/ffi/` | Both-direction examples with a top-level Makefile |
| `docs/ffi-guide.md` | Consolidated FFI guide (syntax, type mapping, troubleshooting) |

## Entry points for modification

**Adding an ABI or a type mapping.** Extend `AbiType::from_str` and `is_valid_for_platform` in `src/backends/common/ffi/import.rs`, add the annotation parsing to `AdeshType::from_str` and the libffi conversion in `to_ffi_type`, then cover both in `tests/abi_ffi_integration.rs` (the versioning and calling-convention tests are the pattern to follow).

**Improving header parsing.** `src/backends/common/ffi/c_header_parser.rs` handles plain function declarations; typedef-aware or conditional-compilation-aware parsing extends there, and the emitted declarations flow through the same `register_extern_function` path as hand-written extern blocks.

**Growing the exported runtime surface.** New C-callable runtime helpers follow `aot_*` in `src/backends/aot/runtime_bridge.rs` (handle in, handle out) or `adesh_rt_arc_*` in `src/execution/runtime_core/interpreter/arc_bridge.rs`, are re-exported from `src/lib.rs`, and, when they must exist without the Rust runtime, get a C counterpart in `lib/adesh_aot_runtime.c` keeping `RuntimeAllocationMetadata` layout identical to the Rust side.

**Tracing and debugging.** `--ffi-debug` sets the registry debug flag through `set_debug`; extending resolution or call tracing happens inside `src/backends/common/ffi/import.rs` where the flag is consulted.

## Related pages

- [Execution backends](features--execution-backends) - how the AOT and Cranelift JIT paths consume extern declarations
- [Memory management](systems--memory-management) - the ARC model the `adesh_rt_arc_*` bridge exposes
- [Package management](features--package-management) - `adl_modules` as an FFI search path and `project_libs` auto-linking
- [Security](security) - the FFI boundary as the trusted-code edge of the memory-safety model
- [Intermediate representations](systems--intermediate-representations) - where extern declarations flow through HIR/LIR to native code
- [Adesh CLI](apps--adesh-cli) - `run`, `compile-aot`, and the FFI flags
