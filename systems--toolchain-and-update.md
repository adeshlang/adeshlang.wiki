# Toolchain and self-update

AdeshLang does not assume a build environment: a pinned LLVM/Clang/LLD toolchain plus MLIR is downloaded from the official llvm-project releases, SHA-256 verified against a versioned manifest, and exposed system-wide, so AOT linking and the GPU backend are reproducible on any machine. A separate self-update system applies incremental component updates with verification and instant rollback. This page maps both systems under `src/toolchain/` and `src/update/`.

## What the toolchain is and why it is pinned

The toolchain manifest `installer/manifests/toolchain-manifest.json` pins two components: `llvm` (clang, clang++, lld/lld-link, llvm-ar, llc; required for AOT compilation) and `mlir` (mlir-opt, mlir-translate; required for the GPU backend). As of this writing the manifest and code pin version **23.1.1** from the release tag `llvmorg-23.1.1`: `LLVM_RELEASE_TAG` in `src/toolchain/manifest.rs`, `SUPPORTED_LLVM_MAJOR = 23` in `src/toolchain/resolver.rs`, and every per-platform URL in the manifest point at `github.com/llvm/llvm-project/releases/download/llvmorg-23.1.1/...`. Binaries come from upstream LLVM release assets, not Adesh-hosted mirrors.

The pin exists for reproducibility: the AOT backend links through clang and lld and the GPU backend lowers through mlir, so the exact compiler version is part of the build contract. The resolver is lenient about what it accepts day-to-day: `is_compatible` requires LLVM major >= 18, and any already-installed LLVM is reused as-is (`is_usable_existing`) instead of triggering a download; the manifest's pinned version governs only what a fresh install downloads.

## Manifest, download, and verification

`src/toolchain/manifest.rs` defines schema v2 of `ToolchainManifest` (components with version/required/description, per-platform download entries with url, sha256, size, format, and kind `archive` or `installer`). The manifest is consumed in priority order: the `--manifest <path|url>` CLI flag, the `ADESH_TOOLCHAIN_MANIFEST` environment variable, `<install-home>/config/toolchain-manifest.json`, then the release asset at `manifest_url()` (which honors `ADESH_REPO` for pre-migration testing). `src/toolchain/download.rs` is a minimal HTTPS downloader built on rustls (no new dependencies): it streams to disk while hashing, follows up to 8 redirects, handles chunked transfer encoding, and enforces connect/read/write timeouts. `src/toolchain/archive.rs` then verifies and extracts: `file_sha256` hashes in bounded chunks, `sha256_matches` compares digests case-insensitively, and `safe_entry_path` rejects absolute paths and `..` traversal before any entry is written. Supported formats are zip (Windows), tar.xz, tar.gz, and tar.zst.

## Installing: `adesh toolchain install`

`src/toolchain/cli/install.rs` implements `adesh toolchain install` with two channels, in decreasing priority:

1. Pinned upstream binaries from the manifest: archives are extracted; the Windows NSIS installer executable is run silently. If a compatible LLVM is already on the machine, it is reused and nothing is downloaded unless `--force` is used.
2. `--use-system-packages`: the system package manager (apt/dnf/pacman/brew/winget) as a fallback when downloads are unavailable.

GPU support: official LLVM release binaries usually lack the NVVM/ROCDL dialect plugins, so `--build-mlir-source` builds mlir-opt, mlir-translate, llc, and clang from the pinned upstream source (`llvm-project-23.1.1.src.tar.xz`, `src/toolchain/source_build.rs`) with `-DMLIR_ENABLE_CUDA=ON`, `-DMLIR_ENABLE_ROCM=ON`, and `-DLLVM_ENABLE_PROJECTS="mlir;clang"`. It needs CMake >= 3.20, Ninja (or Make), a C++ compiler, and Python 3, and takes roughly 30-90 minutes. `mlir_gpu_dialects_available` probes the installed mlir-translate with a minimal `gpu.module` to decide whether a source build is needed. Other flags include `--system`/`--user` scope (see below), `--manifest`, `--components=`, `--dry-run`, and `--allow-unverified` (development only, skips checksum verification).

`src/toolchain/cli/toolchain.rs` provides the other `adesh toolchain` subcommands: `list`, `path`, `check`, `update` (upgrade guidance), `install`, `expose`, and `current` (active toolchain, locations of clang and lld). `src/toolchain/cli/doctor.rs` and `src/toolchain/cli/repair.rs` add diagnostics and repair, and `src/toolchain/cli/crypto.rs` / `pkg.rs` support checksum and package helper paths.

## Discovery and system-wide exposure

`src/toolchain/resolver.rs` is the deterministic discovery layer. `resolve` checks, in order: an explicit `ADESH_TOOLCHAIN`/`ADESHLANG_TOOLCHAIN` path (or `ADESH_LLVM` pointing into a toolchain `bin/`), the bundled `<install-home>/toolchain/llvm` (preferred), then a system clang found on PATH. The result is a `ToolchainPaths` struct with clang, clang++, lld, llvm-config, and the parsed version.

`src/toolchain/expose.rs` implements `adesh toolchain install --system`: it places the toolchain on the system PATH and exports the environment variables (ADESH_HOME, ADESH_TOOLCHAIN, and conditionally ADESH_CLANG, ADESH_LLC, ADESH_MLIR_OPT, ADESH_MLIR_TRANSLATE) so clang/lld/llc/mlir work for every user and program, not just `adesh` itself. On Windows it writes the machine (or user) environment through the registry (`HKLM\...\Session Manager\Environment` / `HKCU\Environment`), preserving `REG_EXPAND_SZ`, and broadcasts `WM_SETTINGCHANGE`. On Unix it symlinks executables into `/usr/local/bin` (user scope: `~/.local/bin`) and writes `/etc/profile.d/adeshlang.sh` (user scope: the shell profile).

## Developer tools in the toolbox

The same module carries developer tools: `src/toolchain/formatter/mod.rs` implements `adesh fmt`/`adesh format` (options: `--write`/`-w`, `--check`, `--tabs`, `--indent`), and `src/toolchain/docgen/mod.rs` implements `adesh docs <in.adesh> <out_dir>` (`generate_docs` at line 202): it walks source files, collects doc comments adjacent to declarations, and renders a single-page HTML document, following relative imports to traverse a small program graph. `src/toolchain/env/mod.rs` defines the `BuiltinEnv` trait that native builtins use to reach the interpreter event loop (promises, timers), and `src/toolchain/timer/mod.rs` is the thread-based `TimerManager` backing timers.

## Self-update: `adesh update` and `adesh rollback`

`src/update/` is the incremental component update system: component-level delta updates (compiler binaries, stdlib, runtime libraries, AI models), an atomic versioned layout (`versions/<version>/` plus `current.json`), SHA-256 verification, safe zero-downtime Windows binary replacement, and instant rollback.

Flow: `src/update/checker.rs` fetches the remote release manifest (`installer/manifests/release-stable.json` on the `adeshlang/adeshlang` main branch by default; channels stable/beta/nightly; `ADESH_UPDATE_URL` overrides the endpoint), compares the installed state in `current.json` with the remote, and computes the per-component delta plus total download size with a small semver comparator. `src/update/installer.rs` (`apply_update`) stages each component in `.update_staging/`, downloads it (`downloader.rs`), verifies the SHA-256 (`verifier.rs`), unpacks into `versions/<latest>/`, and syncs the snapshot into the active installation. `src/update/manifest.rs` defines `CurrentInstallation` (version, channel, timestamps, previous version, per-component installed versions and hashes) and `ReleaseManifest`. `src/update/rollback.rs` restores the previous state from `versions/<prev>` (or a `backup/` fallback). `src/update/mod.rs` wires `adesh update` (`--check`/`-c`, `--channel`, `--url`), `adesh rollback`, and `adesh ai update` (the `ai_model` component, the bundled adesh-coder GGUF weights); after an update, `adesh doctor` runs to confirm installation health.

## Keeping the manifest fresh: CI

`.github/workflows/update-toolchain-manifest.yml` runs on a monthly schedule (`0 4 1 * *`) and on `workflow_dispatch`. It validates every component URL (HEAD check, then a GET stream), computes the live SHA-256 digest and byte size of each artifact, and writes only the `sha256` and `size` fields back into `installer/manifests/toolchain-manifest.json`. A safety check asserts that URLs never change during the run, and if anything differs the workflow opens a pull request (`automation/update-toolchain-manifest`) via `peter-evans/create-pull-request` with the message "chore: refresh toolchain manifest checksums".

## Install and update flows

```mermaid
flowchart LR
    subgraph Install["adesh toolchain install"]
        A["manifest source<br/>(--manifest / env / bundled / release)"] --> B["per-platform URL + sha256"]
        B --> C["rustls download<br/>(download.rs)"]
        C --> D["SHA-256 verify + safe extract<br/>(archive.rs)"]
        D --> E["bundled &lt;home&gt;/toolchain/llvm"]
        E --> F["resolver discovers it<br/>(resolver.rs)"]
        F --> G["expose --system<br/>(PATH + env vars)"]
        D -. "gpu dialects missing" .-> H["--build-mlir-source<br/>(30-90 min)"]
        H --> E
    end

    subgraph Update["adesh update / rollback"]
        U1["checker: fetch release manifest"] --> U2["per-component delta"]
        U2 --> U3["staging download + SHA-256 verify"]
        U3 --> U4["versions/&lt;version&gt;/ snapshot"]
        U4 --> U5["sync into active install"]
        U5 -. "failure" .-> R["rollback: restore previous<br/>(rollback.rs)"]
    end

    CI["monthly CI: refresh sha256 + size<br/>(update-toolchain-manifest.yml)"] --> A
```

## Integration points

- The AOT backend links through the bundled clang/lld and the GPU backend needs mlir-opt/mlir-translate with NVVM/ROCDL dialects; see [GPU compute](features--gpu-compute).
- Installers bootstrap the toolchain during installation; see [Installers](deployment--installers) and the [Release pipeline](deployment--release-pipeline).
- The self-update system replaces the previous manual update scripts referenced by `adesh toolchain update` guidance.

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/toolchain/manifest.rs` | Manifest schema v2, `LLVM_RELEASE_TAG`, manifest URL and resolution order |
| `src/toolchain/download.rs` | Rustls HTTPS downloader that hashes while streaming |
| `src/toolchain/archive.rs` | SHA-256 verification, safe extraction for zip/tar.xz/tar.gz/tar.zst |
| `src/toolchain/resolver.rs` | Toolchain discovery: bundled vs system, `ToolchainPaths`, compatibility checks |
| `src/toolchain/source_build.rs` | MLIR source build with CUDA/ROCm dialects; NVVM probe |
| `src/toolchain/expose.rs` | System-wide PATH and env var exposure (registry / symlinks) |
| `src/toolchain/cli/install.rs` | `adesh toolchain install` channels and options |
| `src/toolchain/cli/toolchain.rs` | `list` / `path` / `check` / `current` subcommands |
| `src/toolchain/formatter/mod.rs` | `adesh fmt` |
| `src/toolchain/docgen/mod.rs` | `adesh docs` HTML generation |
| `src/update/checker.rs` | Remote manifest fetch, version comparison, component delta |
| `src/update/downloader.rs` | Component download |
| `src/update/installer.rs` | Atomic staged install into `versions/<version>/` |
| `src/update/verifier.rs` | SHA-256 verification, archive path sanitization |
| `src/update/rollback.rs` | Restore previous version |
| `src/update/mod.rs` | `adesh update` / `adesh rollback` / `adesh ai update` commands |
| `installer/manifests/toolchain-manifest.json` | The pinned, checksummed manifest |
| `.github/workflows/update-toolchain-manifest.yml` | Monthly checksum refresh PR automation |

## Entry points for modification

- Bump the toolchain pin: change `LLVM_RELEASE_TAG` in `src/toolchain/manifest.rs`, `SUPPORTED_LLVM_MAJOR` in `src/toolchain/resolver.rs`, the component versions and URLs in `installer/manifests/toolchain-manifest.json`, and the source URL in `src/toolchain/source_build.rs`; the CI workflow re-fills checksums.
- Add a component or platform: extend the manifest's `components` map and a `platforms` entry, plus `resolve_components`/`platform_key` handling in `src/toolchain/manifest.rs`.
- Change exposure behavior: `src/toolchain/expose.rs` (scope, symlink targets, registry keys, env vars).
- Change update strategy: `src/update/installer.rs` (staging, snapshot sync) and `src/update/rollback.rs` (restore paths).
- Add an update component type: `ComponentType` in `src/update/manifest.rs` and the delta logic in `src/update/checker.rs`.
