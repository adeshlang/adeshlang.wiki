# Data models

AdeshLang keeps project, package, installation, and update state in a small set of on-disk formats: the `adesh.adl` manifest and `adesh.lock` lockfile for projects, JSON manifests for the installer, toolchain, updates, and AI models, and a `current.json` that records the local installation. In memory, the compiler carries source through AST, HIR, MIR, VIR, and LIR node families.

## ADL manifest (`adesh.adl`)

The manifest parser in `src/ecosystem/manifest.rs` accepts both TOML-style `[section]` headers and brace syntax (`section { ... }`), with `#` and `//` comments, `import "path"` lines, `let`/`const` bindings, and `if` conditionals. Values are strings, numbers, booleans, identifiers, version requirements (`^`, `~`), semantic versions, and typed `path`/`url`/`duration` values, plus arrays, objects, and null. `Manifest::validate()` requires either `project.name` or a `workspace` section. Fields whose names contain `token`, `secret`, `password`, `api_key`, `private_key`, and similar markers are scrubbed into a confidential map (`sanitize_confidential`).

Real section inventory across `demo_project/adesh.adl`, `todo_app/adesh.adl`, and `examples/adl/adesh.adl`:

| Section | Fields observed |
|---|---|
| `project` | `name`, `version`, `template` (`app`), `kind` (`app`), `description`, `authors` |
| `package` | `name`, `edition` (`2026`), `license` (`MIT`) |
| `compiler` | `backend` (`interpreter`), `profile` (`debug`), `opt-level` (`debug`, `O1`) |
| `workspace` | `members` (array) |
| `dependencies` | named entries with version requirements (`^1.0.0`), `path` dependencies, or `{ version = ..., path = ... }` objects |
| `scripts` | name to command string, or `{ command = ..., description = ... }` objects |

`demo_project/adesh.adl` (TOML-style syntax, verbatim):

```toml
[project]
name = "demo_project"
version = "0.1.0"
template = "app"

[compiler]
backend = "interpreter"
opt-level = "debug"
```

`todo_app/adesh.adl` shows the brace syntax with `dependencies` and `scripts` sections; `examples/adl/adesh.lock.adl` is the accompanying lockfile sample.

## Lockfile (`adesh.lock`)

`src/ecosystem/lockfile.rs` defines `LockFile` (written and parsed as `lock { ... }`). Headers: `version` ("1"), `generated-at` (RFC 3339 UTC), `compiler-version` and `adl-version` (both the crate version), `package-id`, then a `dependencies = [ ... ]` array, optional metadata key/value lines, an optional `confidential = { ... }` block (mirrors the manifest scrub), and a final `signature`.

Each dependency entry carries `package-id`, `name`, `version`, `requirement`, `checksum`, `sha256`, `source = { kind, location }`, and optional `features`, `registries`, `transitive`, `target`, and `profile`. Per-dependency `sha256` holds the package digest. The whole-file `signature` is a 64-bit FNV-1a-style hash over the header fields and each dependency's `package-id`/`name`/`version`/`checksum`; `verify_signature()` rejects mismatches. Sample from `examples/adl/adesh.lock.adl`:

```text
lock {
  version = "1"
  generated-at = "2026-07-01T00:00:00Z"
  compiler-version = "0.3.0"
  adl-version = "0.3.0"
  package-id = "adl-sample-app"
  dependencies = [
    {
      package-id = "core@1.0.0"
      name = "core"
      version = "1.0.0"
      requirement = "^1.0.0"
      checksum = "0000000000000000"
      sha256 = "0000000000000000"
      source = { kind = "registry", location = "official" }
    }
  ]
}
```

## Installer manifest (`installer/manifest.json`)

A small JSON schema (`schema: 1`), version `0.3.0`, with a `platforms` map keyed `windows-x86_64`, `linux-x86_64`, `linux-aarch64`, `macos-arm64`, `macos-x86_64`. Each entry lists `artifact` (release archive name), `architecture`, `llvm`/`clang`/`lld` (`"18.x"`), and `requires` (`windows-10`, `glibc-2.28`, `macos-12`).

## Toolchain manifest (`src/toolchain/manifest.rs`)

JSON schema v2. Fields: `adeshVersion`, `defaultComponents` (`["llvm", "mlir"]`), `components` (name to `version`, `required`, `description`), and `platforms` (platform key to per-component `url`, `sha256`, `size`, `format` [`zip`, `tar.xz`, `tar.gz`, `tar.zst`], `kind` [`archive` or `installer`]). Downloads are SHA-256 verified; `--allow-unverified` exists only for development. Resolution order: CLI `--manifest`, the `ADESH_TOOLCHAIN_MANIFEST` env var, `<install-home>/config/toolchain-manifest.json`, then `manifest_url()` (from `ADESH_REPO` or the default `adeshlang/adeshlang`). A bundled copy is staged at `installer/windows/msi/staging/windows-x86_64/config/toolchain-manifest.json`.

Version pinning: the source pins `LLVM_RELEASE_TAG = "llvmorg-23.1.1"` (`src/toolchain/manifest.rs`) with `SUPPORTED_LLVM_MAJOR = 23` (`src/toolchain/resolver.rs`), while `docs/cli-guide.md` and the installer manifest describe a pinned LLVM/Clang/LLD 18.1.8 (18.x) toolchain. The published docs and the in-source pin disagree on the major version.

## Update manifest and installation state (`src/update/manifest.rs`)

`ReleaseManifest` (hosted release feed): `version`, `channel` (`stable`/`beta`/`nightly`), `released_at`, optional `min_updater_version`, and `components` mapping names to `version`, `size`, `sha256`, `url`, `target_arch`, `target_os`. Component types are `compiler`, `stdlib`, `runtime`, `ai_model`, and `tools`. `CurrentInstallation` lives at `<install-home>/current.json`: `version`, `channel`, `installed_at`, `last_checked_at`, `previous_version`, and per-component `version`/`sha256`/`updated_at`. It is written atomically via a temp file and rename.

## AI model manifest (`ai/models/manifest.json`)

Exists and pins the bundled coding model: name `adesh-coder-0.5b`, version `0.3.0`, base model `Qwen/Qwen2.5-Coder-0.5B-Instruct`, architecture `qwen2`, context window 32768. Three GGUF artifacts on Hugging Face (`adeshlang/adesh-coder-0.5b`): `F16` (948.1 MB, reference), `Q4_0` (274.98 MB, default), and `Q8_0` (510.51 MB, high quality), each with `filename`, `quantization`, `size_mb`, `sha256`, `url`, and `recommended_for`. See [AI assistant](features--ai-assistant).

## In-memory compiler structures

| IR | Source | Shape |
|---|---|---|
| AST | `src/parsing/ast.rs` | Parse tree; expression, statement, and declaration nodes, with a literal `Value` enum (line ~968) |
| HIR | `src/ir/hir/mod.rs` | `HirModule` with typed `HirExpr`, `HirStmt`, `HirLiteral`, `HirPattern`, and `HirType` families after desugaring |
| MIR | `src/ir/mir/mod.rs` | `MirModule` of `MirStatement`/`MirRvalue` with `OwnershipKind` and `RefKind` annotations; `src/ir/mir/ownership_graph.rs` holds the ownership/borrow graph |
| VIR | `src/ir/vir/mod.rs` | `VirModule` of `VirInstruction` and `VirTerminator` with `VirType`; the value-based IR used by the interpreter/VM path |
| LIR | `src/backends/common/lir/mod.rs` | `LirModule` of `LirFunction`/`LirBlock`/`LirInst` with `LirType`; the linear instruction IR used by JIT and AOT |
| Runtime values | `src/typesystem/value_optimized.rs`, `src/runtime/nanvalue.rs` | `Value` enum with inline `Number`/`Bool`/`Char`/`Null` and boxed or `Arc` large variants; `NanValue` is a fixed 8-byte NaN-boxed word using quiet-NaN tags for i64/u64, pointers, null, bool, and char, with generation-tagged object handles for ABA protection |

See [Intermediate representations](systems--intermediate-representations) for the IR pipeline and [Execution engine](systems--execution-engine) for how these structures are consumed.
