# Dependencies

AdeshLang is a Cargo workspace backed by a pinned `Cargo.lock`, with Python, Node, and Dart satellites for the AI assistant, MCP server, web editor, docs site, VS Code extension, and the Flutter mobile app. Dependency manifests are the source of truth for this page; versions are as pinned in the manifests.

## Rust workspace (`Cargo.toml`)

Workspace members: the root `adeshlang` package, `als`, `editor`, `mobile/bridge`, and `crates/adesh-wasm`. Resolver 2, edition 2024, Rust 2024 lints default to allow. Features: `mimalloc` (optional global allocator), `allow_internal_network` (SSRF opt-out for HTTP), `print-bench`. The release profile uses `lto = "fat"`, `codegen-units = 1`, and `panic = "abort"`.

| Group | Crates (versions from `Cargo.toml`) | Role |
|---|---|---|
| Serialization and utility | `serde` 1.0 (+derive), `serde_json` 1.0, `regex` 1.9, `num-bigint` 0.4, `num-traits` 0.2, `chrono` 0.4, `chrono-tz` 0.9, `rustc-hash` 1.1, `rand` 0.8, `once_cell` 1, `unicode-width` 0.2, `itoa` 1.0, `ryu` 1.0, `colored` 2.0 | Data exchange, regex, bignums, time, hashing, output formatting |
| Crypto | `sha1`/`sha2`/`sha3` 0.10, `blake2` 0.10, `blake3` 1.5, `hmac` 0.12, `hkdf` 0.12, `argon2` 0.5, `pbkdf2` 0.12, `scrypt` 0.11, `aes-gcm` 0.10, `chacha20poly1305` 0.10, `ed25519-dalek` 2.1, `x25519-dalek` 2.0, `rsa` 0.9, `p256`/`p384`/`p521` 0.13, `ecdsa` 0.16, `subtle` 2.5, `zeroize` 1.7, `hex` 0.4, `base64` 0.22, `uuid` 1.10, `x509-parser` 0.16, `pem` 3.0, `der` 0.7, `jsonwebtoken` 10.4 | Hash, AEAD, key exchange, signatures, JWTs, certificate parsing; see the [Standard library](features--standard-library) and [Security](security) |
| Compression (non-wasm) | `flate2` 1.0, `brotli` 7.0, `zstd` 0.13, `lz4_flex` 0.11, `lzma-rs` 0.3, `zip` 2.2, `tar` 0.4, `crc32fast` 1.4, `adler2` 2.0 | Archive and stream compression for packaging and distribution |
| TLS and networking | `rustls` 0.23 (ring), `rustls-pki-types` 1.7, `rustls-pemfile` 2.1, `webpki-roots` 0.26, `rustls-native-certs` 0.7, `rcgen` 0.13, `quinn` 0.11 (QUIC), `tokio` 1.38, `socket2` 0.5 | TLS without OpenSSL, native/root trust stores, QUIC, async runtime |
| Code generation | `cranelift` 0.110, `cranelift-codegen`/`-frontend`/`-module`/`-object`/`-jit`/`-native` 0.110, `target-lexicon` 0.12, `wasmtime` 36.0.7 | Native JIT and AOT via Cranelift; WebAssembly backend via Wasmtime |
| TUI | `ratatui` 0.30, `crossterm` 0.27 | Text UI rendering and terminal I/O for the editor and CLI UI |
| FFI and platform | `libffi` 3.2 (non-Android, non-wasm), `libloading` 0.8, `libc` 0.2, `windows-sys` 0.52, `rpassword` 7, `num_cpus` 1.16; `getrandom` 0.2 (js) on wasm32 | Foreign function calls, dynamic loading, console input, CPU detection |
| Optional allocator | `mimalloc` 0.1 (optional, feature `mimalloc`) | Opt-in global allocator |
| Dev and build | `criterion` 0.5 (bench), `tempfile` 3, `cc` 1.0 | Benchmarks, temp dirs, C build glue |

Notable pins: cranelift family at 0.110, wasmtime at 36.0.7, rustls at 0.23. The external LLVM toolchain (Clang/LLD/LLC) is documented as 18.1.8 in `docs/cli-guide.md`; the in-source toolchain manifest pins LLVM 23.1.1 (see [Data models](reference--data-models)).

## Per-crate Rust dependencies

| Crate | Dependencies |
|---|---|
| `als` (`als/Cargo.toml`) | `lsp-server` 0.7, `lsp-types` 0.95, `serde`/`serde_json` 1.0, `log` 0.4, `env_logger` 0.11, `adeshlang` (path), `crossbeam-channel` 0.5, `notify` 6.1 (file watching), `rayon` 1.10 (thread pool), `once_cell` 1.19 |
| `adesh-editor` (`editor/Cargo.toml`) | `ratatui` 0.30, `crossterm` 0.27, `tokio` 1.38 (rt-multi-thread, macros, process, time), `lsp-types` 0.95, `serde`/`serde_json`, `toml` 0.8, `dirs` 5.0, `regex` 1.9, `unicode-width` 0.2, `crossbeam-channel` 0.5, `once_cell` |
| `adesh-mobile-bridge` (`mobile/bridge/Cargo.toml`) | `adeshlang` (path), `serde`/`serde_json`, `libc` 0.2, `once_cell`; cdylib/staticlib/rlib for the Flutter FFI layer |
| `adesh-wasm` (`crates/adesh-wasm/Cargo.toml`) | `adeshlang` (path), `serde`/`serde_json`, `once_cell`, `getrandom` 0.2 (js); cdylib/rlib for the browser bundle |

## Python dependencies

| Manifest | Base | Extras |
|---|---|---|
| `ai/pyproject.toml` (adesh-ai 0.3.0, Python >= 3.9) | `pyyaml >= 6.0` | `train`: `torch>=2.0.0`, `transformers>=4.30.0`, `peft>=0.4.0`, `accelerate>=0.20.0`; `inference`: `torch>=2.0.0`; `export`: `onnx>=1.14.0`; `dev`: `pytest>=7.0.0` |
| `mcp/pyproject.toml` (adeshlang-mcp 0.3.0, Python >= 3.10) | `mcp>=1.0.0`, `fastmcp>=0.1.0` | Console script `adesh-mcp`; see [MCP integration](features--mcp-integration) |

## Node dependencies

| Manifest | Runtime | Dev/build |
|---|---|---|
| `web_editor/package.json` (adesh-web-editor 0.3.0) | `react` 19, `react-dom` 19, `monaco-editor` 0.52.2, `@monaco-editor/react` 4.7, `lucide-react`, `clsx`, `tailwind-merge` 3.0.2 | `vite` 6.2, `typescript` ~5.7.3, `tailwindcss` 4.0.9 + `@tailwindcss/vite`, `@vitejs/plugin-react` 4.3.4, `@types/react`(-dom) |
| `docs-website/package.json` (pnpm 10.34.5) | Docusaurus 3.10.2 (`@docusaurus/core`, `preset-classic`, `theme-classic`, `theme-mermaid`, `plugin-client-redirects`), `@easyops-cn/docusaurus-search-local` 0.51.0, `@mdx-js/react` 3.1.1, `prism-react-renderer` 2.4.1, `react`/`react-dom` 18.2 | `typescript` ^5.6.3, `clsx`, `dotenv` |
| `als-vscode/package.json` (adesh-vscode 0.3.0, engine `vscode ^1.75.0`) | `vscode-languageclient` ^9.0.1 | `@types/node` ^20, `@types/vscode` ^1.75, `typescript` ^5, `@vscode/vsce` ^3.9.2 |

## Dart dependencies (`mobile/flutter/pubspec.yaml`)

Flutter SDK `^3.11.0`. Runtime: `cupertino_icons` ^1.0.8, `ffi` ^2.1.3 (links the Rust mobile bridge), `path_provider` ^2.1.4, `shared_preferences` ^2.3.2, `share_plus` ^10.0.0, `file_picker` ^8.0.0, `google_fonts` ^6.2.1, `url_launcher` ^6.3.2. Dev: `flutter_lints` ^6.0.0.

## License hygiene

`THIRD_PARTY_LICENSES/` currently holds `README.txt`, which states that release archives place licenses and notices for redistributed third-party components in that directory, and that release packaging must populate it with the LLVM/Clang/LLD license and attribution files matching the pinned toolchain payload. See [Security](security) for the upstream advisory policy, and [By the numbers](by-the-numbers) for counts of supported crates and formats.
