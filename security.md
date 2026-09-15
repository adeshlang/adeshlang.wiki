# Security

AdeshLang combines compile-time memory safety with several runtime, transport, and supply-chain controls. These controls protect the toolchain and its execution boundaries; they do not make application logic, deployment configuration, or explicitly unsafe code secure automatically.

## Security model

The model has five layers:

1. **Rust host:** the memory-safe Rust implementation and its dependencies.
2. **Compiler and type system:** parsing, type checking, ownership, borrowing, lifetimes, drop analysis, and safety validation.
3. **Execution backends:** the interpreter, bytecode VM, JIT, AOT, and WASM execution paths.
4. **Runtime and standard library:** HTTP, TLS, cryptography, process access, JSON, and other capabilities.
5. **Application semantics:** the behavior, authorization rules, and data handling chosen by the application.

Security bugs that let safe source code cause memory corruption, type confusion, a sandbox escape, or unauthorized host access are toolchain vulnerabilities. Layers 4 and 5 also expose application capabilities, so a correctly compiled program can still have an authorization flaw, run an unsafe command, or disclose a secret.

## Compile-time safety

Safe AdeshLang code is checked for ownership, borrowing, lifetimes, and deterministic drop behavior before a backend runs. The intended guarantee covers use-after-free, double-free, dangling pointers, and data races in safe code. Region allocation and compile-time drop insertion make resource ownership explicit rather than relying on a garbage collector. Runtime checks still handle cases the compiler cannot prove, such as array bounds and some casts.

This is a memory-corruption defense, not a complete application security model. `unsafe` blocks, `extern` declarations, raw pointers, `alloc`/`free`, and shared reference escape hatches are explicit review boundaries. A compiler or backend bug that reintroduces memory corruption from safe source is a security issue. See [Memory safety](systems--memory-safety).

## Runtime and library protections

The [Standard library](features--standard-library) includes a broad `Crypto` module: SHA-1/2/3, BLAKE2/3, HMAC, HKDF, Argon2, PBKDF2, scrypt, AES-GCM, ChaCha20-Poly1305, Ed25519, X25519, RSA, P-256/P-384/P-521, ECDSA, and JWT support. The `adesh crypto` CLI exposes related operations. AEAD modes, password hashing, constant-time verification, and secret zeroization are intended secure paths; MD5, SHA-1, DES, and ECB are legacy interoperability options and are not suitable for new security work.

TLS uses `rustls` rather than OpenSSL, with native certificates and `webpki-roots` available for trust stores. Certificate and hostname verification are enforced by default. The TLS implementation also covers server certificates, mTLS configuration, and ALPN; trust-store or protocol-verification bypasses should be reported.

HTTP internal-network access is blocked by default as an SSRF defense. The check covers localhost, loopback, link-local, and private ranges. The exact Cargo feature `allow_internal_network` gates the opt-out. It is disabled by default, and production builds should not enable it. A build with the feature enabled is responsible for its own network egress policy.

## Supply-chain controls

- The toolchain manifest pins upstream artifacts and their SHA-256 digests. Downloads are hashed before installation; `--allow-unverified` is intended only for development.
- ADL lockfiles record resolved dependencies and their integrity data. Package contents are checked before they are loaded into the local dependency tree.
- `D:\Projects\AdeshLang\ai\models\manifest.json` pins AI model URLs, versions, filenames, and SHA-256 digests.
- Self-update verification hashes downloaded files, and the updater can restore the prior installation from its version or backup snapshot if an update fails.

See [Toolchain and self-update](systems--toolchain-and-update), [Package management](features--package-management), and [AI assistant](features--ai-assistant). Keep lockfiles under review and treat changes to a manifest or dependency digest as security-sensitive.

## Trust boundaries

FFI is the primary unsafe boundary. Code under `D:\Projects\AdeshLang\src\backends\common\ffi\` bridges to foreign runtimes and must not be treated as covered by the safe-language guarantee. Review every FFI declaration, raw pointer operation, allocation pair, and ownership conversion.

The WASM backend runs modules through `wasmtime`, providing a sandbox boundary for untrusted programs. The browser-based [Web editor](apps--web-editor) uses the WASM interpreter build, but any host integration still needs review. A bare `adesh run` process has the host user's privileges; `Process` APIs are capabilities, not a sandbox. Use WASM, a container, or an operating-system sandbox for untrusted code.

The example and demo trees are explicitly out of scope for security guarantees and are not reference implementations: `D:\Projects\AdeshLang\examples\` and `D:\Projects\AdeshLang\demo_project\`. The policy also treats testing and documentation snippets as illustrative.

## Reporting vulnerabilities

Use GitHub Security Advisories through the repository's **Security** tab and **Report a vulnerability** action. The report remains private while it is handled. Do not publish a security issue, pull request, discussion, exploit, or proof of concept before a fix is released. Include the affected component and version, reproduction steps, impact, feature flags, and a private proof of concept when available.

AdeshLang is pre-1.0 and supports only the latest `0.3.x` series. `0.2.x` and earlier releases are end of life and do not receive fixes. The handling targets are:

| Stage | Target |
| --- | --- |
| Acknowledgment | Within 48 hours |
| Triage decision | Within 5 business days |
| Critical/high fix | Typically 14–30 days after confirmation, as soon as practical |
| Medium/low fix | Usually the next normal release |
| Status updates | At least every 7 days while open |
| Disclosure | After a fixed release and time for users to upgrade |

The default coordinated-disclosure interval is 90 days between confirmation and public disclosure. The project may coordinate an earlier disclosure for active exploitation or another urgent condition.

## Limitations and out-of-scope cases

The policy does not classify the following as toolchain vulnerabilities:

- Application authentication, authorization, business-logic, or input-policy flaws.
- Code using `unsafe`, FFI, raw pointers, or manual allocation where the programmer accepted the safety boundary.
- Builds compiled with `allow_internal_network`.
- Misuse of legacy cryptography or poor key and nonce management.
- Untrusted programs run as a bare host process rather than inside WASM or an OS sandbox.
- Secrets committed to source, environment leakage, and deployment misconfiguration.
- Vulnerabilities in upstream crates, which are tracked through upstream advisories and dependency updates.

Documentation gaps found through an out-of-scope report are still useful and may be fixed.

## Hardening guide

Run the latest `0.3.x` release. Keep `allow_internal_network` disabled in production and apply an explicit network allow-list or egress policy where possible. Run untrusted programs in WASM or an OS sandbox. Validate URL inputs before calling HTTP, use Argon2id with unique salts for passwords, prefer AEAD encryption, never reuse nonces, and use `SecretBytes` or `SecretString` for key material. Reject MD5, SHA-1, DES, and ECB for new security work. Review ADL lockfile changes, audit all unsafe and FFI boundaries, and report uncertain behavior privately.

## Key source files

| File | Purpose |
| --- | --- |
| `D:\Projects\AdeshLang\SECURITY.md` | Scope, supported releases, security properties, reporting, disclosure, and hardening policy |
| `D:\Projects\AdeshLang\Cargo.toml` | `allow_internal_network` feature and crypto/TLS dependency declarations |
| `D:\Projects\AdeshLang\src\parsing\` | Parsing and compile-time safety pipeline entry points |
| `D:\Projects\AdeshLang\src\typesystem\safeguards\mod.rs` | URL and internal-network safeguards |
| `D:\Projects\AdeshLang\src\runtime\stdlib_src\crypto\` | Cryptographic and secret-memory standard-library implementation |
| `D:\Projects\AdeshLang\src\runtime\stdlib_src\tls\` | TLS policy, certificate, client, and server implementation |
| `D:\Projects\AdeshLang\src\toolchain\manifest.rs` | Toolchain manifest loading and pinned artifact metadata |
| `D:\Projects\AdeshLang\src\update\verifier.rs` | SHA-256 verification and archive-entry path sanitization |
| `D:\Projects\AdeshLang\src\update\rollback.rs` | Restoration of a previous installation snapshot |
| `D:\Projects\AdeshLang\src\ecosystem\lockfile.rs` | ADL lockfile dependency and integrity records |
| `D:\Projects\AdeshLang\ai\models\manifest.json` | Pinned AI model artifacts and SHA-256 digests |
| `D:\Projects\AdeshLang\src\backends\common\ffi\` | Foreign-function boundary and interop code |
| `D:\Projects\AdeshLang\crates\adesh-wasm\src\lib.rs` | WASM interpreter bindings used by web execution |
