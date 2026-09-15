# Standard library

AdeshLang's standard library provides portable language primitives, zero-GC
containers, OS integration, and user-facing modules for common application
work. It has two complementary halves: Rust layers for low-level guarantees
and platform integration, and readable `.adesh` modules that compose those
operations into the public API.

## Design

The split keeps the smallest layer usable without an allocator or operating
system, while leaving heap management and native facilities opt-in. It also
keeps higher-level library behavior inspectable and modifiable in AdeshLang
instead of hiding every API behind Rust.

```mermaid
flowchart TD
    Program["Adesh program"] --> Modules[".adesh modules"]
    Modules --> Builtins["Registered runtime builtins"]
    Builtins --> Runtime["runtime/stdlib_src"]
    Runtime --> Std["adesh_std"]
    Std --> Alloc["adesh_alloc"]
    Alloc --> Core["adesh_core"]
    Builtins --> Backend["Backend builtin registry"]
    Backend --> Bridge["stdlib_bridge value conversion"]
    Core --> Portable["GPU, no_std, and embedded-friendly base"]
```

- **`adesh_core`** has no allocator, OS, or heap requirement. Its traits,
  slices, iterators, ownership helpers, layout types, and intrinsics form the
  portable base.
- **`adesh_alloc`** adds heap-backed collections and reference counting without
  garbage collection. It is OS-independent, but it still requires a usable
  heap.
- **`adesh_std`** builds on the lower layers for files, networking, threads,
  time, asynchronous primitives, processes, and OS abstractions.
- **`.adesh` modules** provide names such as `HTTP`, `Crypto`, `Path`, and
  `Time`. Their implementations can call native builtins registered by the
  Rust runtime.

The layers are re-exported from
`D:\Projects\AdeshLang\src\lib.rs` and exposed through
`D:\Projects\AdeshLang\src\stdlib\mod.rs`.

## Rust layers

### `adesh_core`

The implementation in `D:\Projects\AdeshLang\src\stdlib\adesh_core\` contains:

- Primitive contracts in `traits.rs`, including `Copy`, `Clone`, `Eq`, `Ord`,
  `Numeric`, `Send`, `Sync`, and `Drop`.
- `Option` and `Result` re-exports, iterator traits, and slice operations.
- `Layout` and `Align` for size, alignment, and padding calculations.
- Ownership helpers for owning, borrowing, and mutable borrowing.
- Atomic ordering, compiler fences, branch hints, pointer copy operations,
  byte writes, size/alignment queries, and other low-level intrinsics.

The source documents this layer as no-allocator, no-OS, no-heap, GPU-friendly,
`no_std`-compatible, and embedded-compatible. `Option` and `Result` currently
come from Rust's standard library and are marked for future replacement.

### `adesh_alloc`

`D:\Projects\AdeshLang\src\stdlib\adesh_alloc\mod.rs` re-exports:

- `Arc` and `Weak`, with atomic strong/weak counts and deterministic `Drop`.
- `Vec`, `VecDeque`, `String`, `Box`, `HashMap`, `HashSet`, `BTreeMap`,
  `BTreeSet`, and ordered map/set types.
- `BinaryHeap`, `PriorityQueue`, `Queue`, `Stack`, `RingBuffer`, `BitSet`, and
  slice helpers.
- The `Allocator` trait, `GlobalAllocator`, and a global allocator accessor.

The custom `Arc` in
`D:\Projects\AdeshLang\src\stdlib\adesh_alloc\arc.rs` uses compare-exchange
loops for cloning, release/acquire ordering during destruction, and an
implicit weak reference. Its documentation describes a thread-safe
reference-counted pointer with no garbage collection. It does **not** make a
~2 ns clone/drop performance claim; such a number should not be treated as a
stdlib guarantee.

### `adesh_std`

`D:\Projects\AdeshLang\src\stdlib\adesh_std\mod.rs` exposes file `Read` and
`Write` traits, `File`, `Instant`, and the native modules:

- `io`, `os`, `time`, and process management.
- Networking on non-Wasm targets.
- Thread handles, sleep/yield/park helpers, and a `Thread::spawn` wrapper.
- A `Future`/`Poll` abstraction and adapters compatible with Rust futures.

`ProcessBuilder` in
`D:\Projects\AdeshLang\src\stdlib\adesh_std\process.rs` configures arguments,
environment, working directory, and standard streams. It can spawn a child,
wait for status, capture output, query IDs, kill a child, and report structured
process errors.

## `.adesh` module catalog

These files are source modules, not separate Rust crates. Names in the
capabilities column are representative entry points; native operations often
delegate to the builtin registry.

| Module | Capabilities | File |
| --- | --- | --- |
| `IO` | `IOResult`/`IOError`, readers, line and byte helpers, UTF-8 stream operations, printing and file-oriented I/O | `D:\Projects\AdeshLang\src\stdlib\IO.adesh` |
| `Time` | Dates, durations, leap years, epoch conversion, formatting/parsing, time zones, and arithmetic | `D:\Projects\AdeshLang\src\stdlib\Time.adesh` |
| `HTTP` | Status codes, requests and responses, clients, servers, routing, headers, middleware, HTTP/1.1, HTTP/2, and HTTP/3-oriented APIs | `D:\Projects\AdeshLang\src\stdlib\HTTP.adesh` |
| `TLS` | Client/server connection wrappers, options, trust stores, custom CA material, certificate handling, reads/writes, and negotiated protocol access | `D:\Projects\AdeshLang\src\stdlib\TLS.adesh` |
| `WebSocket` | RFC 6455 messages, close codes, client/server configuration, async connections, protocol lists, and WSS support | `D:\Projects\AdeshLang\src\stdlib\WebSocket.adesh` |
| `Crypto` | Hashes, HMAC/HKDF, password hashing, AEAD, signatures, key exchange, JWT/JWK helpers, and secure byte operations | `D:\Projects\AdeshLang\src\stdlib\Crypto.adesh` |
| `Compression` | Gzip, zstd, Brotli, LZ4, XZ, streaming helpers, archives, and output-size controls | `D:\Projects\AdeshLang\src\stdlib\Compression.adesh` |
| `Encoding` | UTF-8/16/32 and ASCII conversion, validation, Base64, hex, percent encoding, and binary/text helpers | `D:\Projects\AdeshLang\src\stdlib\Encoding.adesh` |
| `Env` | Get/set/remove/clear environment variables, defaults, enumeration, current directory, and environment-file helpers | `D:\Projects\AdeshLang\src\stdlib\Env.adesh` |
| `Path` | Cross-platform path parsing, roots and prefixes, components, normalization, joining, resolution, and path predicates | `D:\Projects\AdeshLang\src\stdlib\Path.adesh` |
| `Process` | Signals, stdio modes, exit status, process spawning, waiting, output capture, termination, and environment configuration | `D:\Projects\AdeshLang\src\stdlib\Process.adesh` |
| `Random` | Integer, float, Boolean, byte, byte-array, string, sampling, shuffling, distributions, and UUID conveniences | `D:\Projects\AdeshLang\src\stdlib\Random.adesh` |
| `System` | OS and architecture information, command-line arguments, environment access, memory information, and exit | `D:\Projects\AdeshLang\src\stdlib\System.adesh` |
| `URL` | Parsing, resolution, joining, builders, patterns/templates, file/data URLs, IDNA conversion, and URL security views | `D:\Projects\AdeshLang\src\stdlib\URL.adesh` |

### Native networking details

The native runtime behind these wrappers is in
`D:\Projects\AdeshLang\src\runtime\stdlib_src\http\` and
`D:\Projects\AdeshLang\src\runtime\stdlib_src\tls\`.

- **HTTP** has separate HTTP/1, HTTP/2, and HTTP/3 protocol modules, plus
  clients, servers, routing, proxying, caching, multipart, SSE, structured
  fields, schema/DTO support, and policy checks. TLS integration uses
  `rustls`; the HTTP/3 and QUIC server path uses `quinn` with `tokio`.
- **TLS** uses `rustls`, `rustls-pki-types`, `rustls-pemfile`,
  `webpki-roots`, native certificates, and `rcgen`. Its policy supports TLS
  versions, hostname verification, custom roots, ALPN, and client
  certificate authentication. The connection API accepts a client
  certificate and key, which supports mTLS configurations.
- **WebSocket** has native frame and handshake code under
  `D:\Projects\AdeshLang\src\runtime\stdlib_src\http\websocket\`. Its
  asynchronous transport uses the runtime's native networking stack; WSS
  uses the TLS layer. It supports protocol lists, configurable verification,
  connection timeouts, and server certificates.

Protocol details and the ATP networking specification belong in the protocol
documentation, not this catalog. See the existing
`D:\Projects\AdeshLang\docs\http-guide.md` and
`D:\Projects\AdeshLang\docs\networking-guide.md`.

## Runtime registration

There are two related registration paths:

1. `D:\Projects\AdeshLang\src\runtime\stdlib_src\mod.rs` assembles the
   language-facing `BuiltinRegistry`. A lazy singleton calls each module's
   `register_all` function, records callback names, categories, and
   descriptions, then `create_stdlib()` returns a clone of the registry.
   Explicit `cfg(not(target_arch = "wasm32"))` guards exclude compression,
   DNS, networking, TLS, HTTP, and ATP registrations on Wasm.
2. `D:\Projects\AdeshLang\src\backends\common\builtins\mod.rs` owns the
   backend ABI registry of `RuntimeValue` callbacks. It registers primitive
   operations, method aliases, async/thread functions, environment helpers,
   and bridge names such as `crypto.sha256`, `path.join`, `http.get`,
   `url.parse`, and `tls.connect`.

The backend implementation groups shared low-level functions in
`D:\Projects\AdeshLang\src\backends\common\builtins_modules\`. The
`stdlib_bridge` in
`D:\Projects\AdeshLang\src\backends\common\builtins\stdlib_bridge.rs` converts
backend `RuntimeValue` values to AST `Value` values, dispatches through the
runtime stdlib registry, and converts the result back. It also provides
wrappers for JIT, NJIT, AOT, and Wasm paths.

The interpreter invokes `BuiltinEnv` callbacks directly. Compiled backends
use the backend registry and bridge, so the same stdlib name can reach the
same registered implementation across execution engines. This boundary is
part of the [execution engine](systems--execution-engine).

## Runtime source directories

`D:\Projects\AdeshLang\src\runtime\stdlib_src\` contains the Rust
implementations of the runtime stdlib: core values, collections, async
runtime, concurrency, filesystem, JSON, math, crypto, encoding, URL, system
helpers, and native networking modules. It also contains the registry that
constructs the builtin set.

`D:\Projects\AdeshLang\src\runtime\stdlib\mod.rs` is a compatibility facade
that re-exports `stdlib_src`. The older runtime location remains available
because `D:\Projects\AdeshLang\src\stdlib\mod.rs` re-exports it for backward
compatibility. New native functionality should normally be placed in the
corresponding `stdlib_src` module, with compatibility exports preserved when
needed.

## Portability and memory modes

Portability is determined at both compile time and operation time:

- `adesh_core` is the portable baseline and is the appropriate layer for
  GPU, `no_std`, and embedded-oriented code.
- The runtime registry always includes core, collections, system, IO, JSON,
  math, async, concurrency, decorators, filesystem, path, random, crypto,
  encoding, URL, and SIMD modules unless a specific operation lacks a target
  implementation.
- `compression`, `dns`, `net`, `tls`, `http`, and ATP are explicitly
  non-Wasm in `D:\Projects\AdeshLang\src\runtime\stdlib_src\mod.rs`.
  `adesh_std::net` is also explicitly non-Wasm.
- The compression dependencies in
  `D:\Projects\AdeshLang\Cargo.toml` are under
  `target.'cfg(not(target_arch = "wasm32"))'.dependencies`, along with the
  native TLS/networking and OS dependency group.
- In this checkout, the cryptography dependency block is in the general
  dependency section rather than that target-specific block. Individual
  crypto APIs may still have target guards, so a crypto operation must be
  checked for the target instead of being assumed native-only.

`RuntimeConfig.embedded` is documented in
`D:\Projects\AdeshLang\src\toolchain\config\mod.rs` as stack-plus-arena mode
with heap and ARC disabled. CLI setup applies
`MemoryPolicy::embedded()` from
`D:\Projects\AdeshLang\src\memory\policies\mod.rs`, which sets
`allow_heap`, `allow_arc`, and `allow_weak` to `false`. The runtime allocator
and ARC helpers reject those operations. Therefore:

- Use `adesh_core` and stack/arena ownership in embedded programs.
- Do not assume that an `adesh_alloc` type is usable merely because its Rust
  module compiles; its heap-dependent operations are unavailable under the
  embedded policy.
- OS modules such as process, filesystem, native networking, and TLS require
  a target and runtime environment that provide those facilities.

## Security boundaries

`Crypto` exposes cryptographic building blocks and wrappers; it does not turn
arbitrary application protocols into secure designs. Select algorithms,
validate keys and certificates, protect secrets, and use the TLS policy rather
than disabling verification as a general workaround. The compiler's URL
validation blocks localhost and private-network destinations by default for
SSRF protection. The Cargo feature `allow_internal_network` disables that
check; see [Security](security) before enabling it.

## Integration points

- The interpreter and VM resolve language calls through builtin environments;
  JIT/AOT/Wasm backends use `D:\Projects\AdeshLang\src\backends\common\builtins\`
  and the bridge described above.
- ALS completion is maintained separately in
  `D:\Projects\AdeshLang\als\src\completion.rs`. It knows core builtins and
  curated `Math` and `time` members, while semantic symbols provide project
  completions. Add module-specific suggestions there when a new public API
  needs editor completion.
- The web editor runs the Wasm binding in
  `D:\Projects\AdeshLang\crates\adesh-wasm\src\lib.rs`. Its sidebar in
  `D:\Projects\AdeshLang\web_editor\src\components\Sidebar.tsx` documents a
  small builtin subset; it is not a promise that native process, filesystem,
  HTTP, or TLS facilities are available in the browser.
- Memory ownership and value representation connect to the
  [language surface](features--language-surface) and
  [data models](reference--data-models).
- Promises, timers, futures, and threads connect to
  [async and concurrency](features--async-concurrency).
- Dependency and target decisions are tracked in
  [Dependencies](reference--dependencies).

## Key source files

| File | Purpose |
| --- | --- |
| `D:\Projects\AdeshLang\src\stdlib\mod.rs` | Public stdlib module, three-layer exports, compatibility re-exports, and integration helpers |
| `D:\Projects\AdeshLang\src\stdlib\adesh_core\mod.rs` | Core layer exports |
| `D:\Projects\AdeshLang\src\stdlib\adesh_core\traits.rs` | Primitive and numeric trait contracts |
| `D:\Projects\AdeshLang\src\stdlib\adesh_core\layout.rs` | Size, alignment, and layout types |
| `D:\Projects\AdeshLang\src\stdlib\adesh_core\intrinsics.rs` | Atomic ordering, pointer, memory, and compiler helpers |
| `D:\Projects\AdeshLang\src\stdlib\adesh_alloc\mod.rs` | Allocator-layer exports |
| `D:\Projects\AdeshLang\src\stdlib\adesh_alloc\arc.rs` | Atomic reference-counted pointer and weak-count lifecycle |
| `D:\Projects\AdeshLang\src\stdlib\adesh_alloc\allocator.rs` | Pluggable allocator trait and global allocator |
| `D:\Projects\AdeshLang\src\stdlib\adesh_std\mod.rs` | OS-facing layer exports and target gates |
| `D:\Projects\AdeshLang\src\stdlib\adesh_std\process.rs` | `ProcessBuilder`, process handles, output, and errors |
| `D:\Projects\AdeshLang\src\stdlib\adesh_std\async_rt.rs` | `Future`, `Poll`, ready/pending futures, and adapters |
| `D:\Projects\AdeshLang\src\runtime\stdlib_src\mod.rs` | Runtime module declarations and `register_all` assembly |
| `D:\Projects\AdeshLang\src\runtime\stdlib_src\registry.rs` | Callback registry, categories, and descriptions |
| `D:\Projects\AdeshLang\src\runtime\stdlib\mod.rs` | Compatibility re-export of `stdlib_src` |
| `D:\Projects\AdeshLang\src\backends\common\builtins\mod.rs` | Backend `RuntimeValue` registry and builtin aliases |
| `D:\Projects\AdeshLang\src\backends\common\builtins\stdlib_bridge.rs` | Cross-backend value conversion and stdlib dispatch |
| `D:\Projects\AdeshLang\src\backends\common\builtins_modules\mod.rs` | Builtin module grouping and re-exports |
| `D:\Projects\AdeshLang\Cargo.toml` | Feature flags, target gates, and crypto/compression/network dependencies |
| `D:\Projects\AdeshLang\src\toolchain\config\mod.rs` | `RuntimeConfig.embedded` and runtime feature configuration |
| `D:\Projects\AdeshLang\src\memory\policies\mod.rs` | Standard and embedded heap/ARC policies |

## Entry points for modification

### Add a `.adesh` module

1. Add the source file under
   `D:\Projects\AdeshLang\src\stdlib\` with exported functions/classes and
   clear fallback behavior for unavailable native operations.
2. Implement native calls through existing builtin names where possible.
   Keep platform-specific behavior in Rust rather than duplicating it in
   every wrapper.
3. If the module needs new native behavior, add a corresponding
   `D:\Projects\AdeshLang\src\runtime\stdlib_src\` module and `register_all`
   entries, then expose the
   public module object or wrapper.
4. Update the relevant module loader/package inclusion path, tests, docs, ALS
   completion, and browser subset only when the new API applies to those
   consumers.

### Add a Rust builtin

1. Implement the callback in the relevant module under
   `D:\Projects\AdeshLang\src\runtime\stdlib_src\` and register its name,
   category, and description in that module's `register_all`.
2. Add a backend ABI function under
   `D:\Projects\AdeshLang\src\backends\common\builtins\` when compiled
   backends need a direct `RuntimeValue` entry.
3. Add aliases and bridge wrappers in
   `D:\Projects\AdeshLang\src\backends\common\builtins\stdlib_bridge.rs`
   when the builtin must be callable consistently from JIT, NJIT, AOT, or
   Wasm.
4. Apply `cfg` gates for native-only dependencies and provide an explicit
   unsupported-target result where appropriate.
5. Add focused tests. Existing examples include
   `D:\Projects\AdeshLang\tests\tls_test.rs`,
   `D:\Projects\AdeshLang\tests\compression_test.rs`,
   `D:\Projects\AdeshLang\tests\crypto_tests.rs`,
   `D:\Projects\AdeshLang\tests\encoding_tests.rs`,
   `D:\Projects\AdeshLang\tests\json_spec_test.rs`, and the URL tests under
   `D:\Projects\AdeshLang\tests\url\`.

For HTTP, TLS, and WebSocket changes, consult the dedicated
`D:\Projects\AdeshLang\docs\http-guide.md` and
`D:\Projects\AdeshLang\docs\networking-guide.md` before changing protocol
behavior. Keep FFI work in [FFI](features--ffi), not in this page.
