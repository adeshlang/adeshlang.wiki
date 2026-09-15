# Installers

`installer/` contains the packaging sources that turn the release build into per-OS installers: Windows setup EXE, MSI, bootstrapper, and portable ZIP; Linux tarball, install script, `.deb`, and `.rpm`; macOS `.pkg`, `.dmg`, and install script. Every package installs the same core payload and bundles the default AI model, while the LLVM/MLIR toolchain is downloaded at install time, SHA-256 verified against `installer/manifests/toolchain-manifest.json`, and placed inside the installation directory.

## What every package contains

All distributions stage `bin/` (`adesh`, `adl`, `als`, `adesh-editor`), `std/` (from `src/stdlib/`), `config/toolchain-manifest.json`, and `licenses/` (from `LICENSE` and `THIRD_PARTY_LICENSES/`). The default AI model `adesh-coder-0.5b-q4_0.gguf` (~275 MB, Q4_0) is bundled under `<ADESH_HOME>/ai/models/` together with its manifest and the Ollama/OpenRouter deployment configs under `<ADESH_HOME>/ai/deploy/`, so `adesh ai` works offline right after install. Larger quantizations stay opt-in via `adesh ai setup`.

The toolchain is deliberately not shipped. Installers run `adesh toolchain install --system` at install time (or leave it for later), which downloads the pinned LLVM/MLIR artifacts described by the manifest and verifies their SHA-256. The post-install paths are `adesh doctor` to verify the installation and `adesh toolchain install --system` to fetch or repair the toolchain, with `--build-mlir-source` for the GPU-capable MLIR source build and `--use-system-packages` for a distro package manager fallback. See [Toolchain and self-update](systems--toolchain-and-update) for how the download, verification, and exposure work.

## Windows

| Package | Producer | Notes |
| ------- | -------- | ----- |
| Portable ZIP | `scripts/release/build_windows_dist.ps1` | `AdeshLang-0.3.0-<arch>-windows-portable.zip`, x86_64 and aarch64 |
| Setup EXE | `installer/windows/installer.iss` (Inno Setup 6) | `AdeshLang-0.3.0-x86_64-windows-setup.exe`, x64 only |
| MSI | `installer/windows/msi/Product.wxs` + `build-msi.ps1` (WiX v4/v5) | Enterprise MSI, per-machine, registers `ADESH_HOME` and toolchain env vars |
| Bootstrapper | `installer/windows/bundle/Bundle.wxs` + `build-bundle.ps1` (WiX Burn) | Chains the MSI, the toolchain `ExePackage`, and optional VS Build Tools |

The setup EXE is the classic GUI installer: an admin Inno Setup package that installs to `%ProgramFiles%\AdeshLang`, sets machine-wide `ADESH_HOME`, adds `bin\` to the system PATH, offers optional tasks (toolchain download, VS Build Tools, Python, MLIR source build, `.adl`/`.adesh` file associations), and removes the toolchain on uninstall. The MSI serves enterprise deployment: it installs the payload, sets `ADESH_HOME`, `ADESH_TOOLCHAIN`, `ADESH_CLANG`, `ADESH_LLC`, `ADESH_MLIR_OPT`, `ADESH_MLIR_TRANSLATE`, and `PATH`, and runs `adesh toolchain install --system` after `InstallFinalize` (suppressed when the bundle drives it, via `ADESH_MSI_SKIP_TOOLCHAIN`). The Burn bootstrapper installs the MSI first, then the pinned toolchain package (skipped when the machine environment and `toolchain\llvm\bin\clang.exe` already exist), then optionally Visual Studio Build Tools, controllable with `/v VSBuildToolsInstall=1`.

Windows ARM64 ships the portable ZIP only; the installer scripts accept an `aarch64` arch parameter, but the GUI installer and MSI/bundle builds are x86_64-only in `release.yml`.

## Linux

| Package | Producer | Notes |
| ------- | -------- | ----- |
| Tarball | `scripts/release/package_unix.sh` | `AdeshLang-0.3.0-<arch>-linux-gnu.tar.xz`, x86_64 and aarch64 |
| Install script | `installer/linux/install.sh` | `curl | bash` path, downloads the tarball from GitHub Releases |
| `.deb` | `installer/linux/deb/build-deb.sh` | Needs `dpkg-deb`; `control`, `postinst`, `prerm`, `postrm` |
| `.rpm` | `installer/linux/rpm/build-rpm.sh` | Needs `rpmbuild`; `adeshlang.spec`, optional `--with toolchain` |

`installer/linux/install.sh` requires glibc 2.28+ (musl is rejected) and supports x86_64 and aarch64. As root it installs to `/opt/adeshlang` and links `adesh`, `adl`, `als`, and `adesh-editor` into `/usr/local/bin`; as a normal user it installs to `~/.adeshlang` and links into `~/.local/bin`. It writes `/etc/profile.d/adeshlang.sh` (system) with `ADESH_HOME` and the toolchain variables, then offers the pinned LLVM 23.1.1 toolchain download and finishes with `adesh doctor`. Flags: `--skip-toolchain`, `--with-gpu-source-build`, `--use-system-packages`, `--install-dir`, `--yes`.

The `.deb` installs to `/usr/lib/adeshlang`, symlinks the four binaries into `/usr/bin`, and writes the same profile script. Its `postinst` installs the toolchain only when `ADESH_DEB_INSTALL_TOOLCHAIN=1` is set; otherwise it prints the `adesh toolchain install --system` command. The `.rpm` spec mirrors that behavior (`%post`/`%postun`), with the toolchain prompt controlled by `%{with_toolchain}`. Both packages remove the downloaded `toolchain/` on uninstall. `installer/linux/uninstall.sh` reverses the install-script path.

## macOS

| Package | Producer | Notes |
| ------- | -------- | ----- |
| Tarball | `scripts/release/package_unix.sh` | `AdeshLang-0.3.0-<arch>-macos.tar.xz`, arm64 and x86_64 |
| Install script | `installer/macos/install.sh` | Published on releases as `install-macos.sh` |
| `.pkg` | `installer/macos/build-pkg.sh` | `pkgbuild` + `productbuild`, min macOS 12, optional Developer ID signing and notarization |
| `.dmg` | `installer/macos/build-dmg.sh` | Drag-install image with `Install-AdeshLang.command` |

`installer/macos/install.sh` installs to `/Library/Application Support/AdeshLang` (system) or `~/.adeshlang` (`--user`), links the tools into `/usr/local/bin`, writes `/etc/profile.d/adeshlang.sh`, and offers the pinned LLVM 23.1.1 toolchain. `--use-system-packages` installs LLVM 18 via Homebrew (`llvm@18`) instead of the pinned tarball.

`build-pkg.sh` produces a two-component product: a core package (`org.adeshlang.pkg.core`) with the payload and postinstall, and a payload-free toolchain-trigger package (`org.adeshlang.pkg.toolchain-trigger`). The install choice state cannot reach package scripts, so the trigger's postinstall writes `/tmp/.adesh-install-toolchain`, and the core postinstall runs `adesh toolchain install --system` exactly when that flag exists. The trigger must be listed before the core in `installer/macos/scripts/choices.xml` so the flag is written first. With `ADESH_SIGNING_IDENTITY` and `ADESH_NOTARY_PROFILE` set, `productbuild --sign` runs and the result is notarized and stapled. `build-dmg.sh` stages a draggable `AdeshLang` folder plus `Install-AdeshLang.command`, builds with `create-dmg` or plain `hdiutil` (UDZO), and the same env vars sign and notarize the image. `installer/macos/uninstall.sh` removes what the tools created (symlinks, the profile script, the install directory).

## Bundled versus downloaded

| Payload | Where it comes from | Verified |
| ------- | ------------------- | -------- |
| Binaries, stdlib, licenses | Release build via `package_unix.sh` / `build_windows_dist.ps1` | Release checksums |
| AI model `adesh-coder-0.5b-q4_0.gguf` | Bundled in the installer; local `ai/models/` or downloaded per `ai/models/manifest.json` | SHA-256 against the AI model manifest |
| LLVM/MLIR toolchain | Downloaded at install time from pinned URLs in the toolchain manifest | SHA-256 before extraction; empty `sha256` blocks the download by design |

The toolchain lands at `<install-dir>/toolchain/llvm` and is registered system-wide, so a fresh install never ships LLVM and an uninstall removes the toolchain along with the product. If a compatible LLVM already exists on the machine, it is reused and nothing is downloaded.

## Self-update

Installed copies update through `adesh update`, the incremental component updater under `src/update/` that fetches a release manifest, applies per-component deltas, verifies SHA-256, and keeps an atomic versioned layout with rollback. See [Toolchain and self-update](systems--toolchain-and-update) for the full flow. For Windows machines that update from a local build rather than the updater, `scripts/update_installed.ps1` scans an existing `<ADESH_HOME>` (from the environment, the Inno registry key, or PATH), compares it with the workspace release build, copies only modified or new files, preserves the installed toolchain, Python environments, and AI models, and auto-elevates. Its flags are `-TargetDir`, `-SkipBuild`, and `-WhatIf` for a dry run.

## Installer manifests

`installer/manifests/` holds the two manifests consumed by the whole delivery surface:

- `installer/manifests/toolchain-manifest.json` (schema 2): pins the `llvm` and `mlir` component versions (currently 23.1.1), lists each platform's download URL, and carries `sha256` and `size` fields filled by CI. It is copied into every distribution at `config/toolchain-manifest.json` and its URLs are never rewritten by automation.
- `installer/manifest.json` (schema 1): a lightweight platform map naming each artifact (`AdeshLang-0.3.0-windows-x86_64.zip`, `...-linux-x86_64.tar.xz`, ...) with architecture, toolchain majors, and OS requirements such as `windows-10`, `glibc-2.28`, and `macos-12`.

## Key source files

| File | Purpose |
| ---- | ------- |
| `installer/manifest.json` | Schema-1 per-platform artifact and requirement map |
| `installer/manifests/toolchain-manifest.json` | Schema-2 toolchain download contract with SHA-256 |
| `installer/windows/installer.iss` | Inno Setup GUI installer for the setup EXE |
| `installer/windows/msi/Product.wxs` | WiX enterprise MSI definition and env registration |
| `installer/windows/msi/build-msi.ps1` | MSI build script |
| `installer/windows/bundle/Bundle.wxs` | WiX Burn bootstrapper chain (MSI + toolchain + VS Build Tools) |
| `installer/windows/bundle/build-bundle.ps1` | Bootstrapper build script |
| `scripts/release/build_windows_dist.ps1` | Windows staging, portable ZIP, and AI model bundling |
| `installer/linux/install.sh` | curl-pipe install script, system and user modes |
| `installer/linux/uninstall.sh` | Linux uninstaller for the install-script path |
| `installer/linux/deb/build-deb.sh` | `.deb` builder (with `control`, `postinst`, `prerm`, `postrm`) |
| `installer/linux/rpm/build-rpm.sh` | `.rpm` builder (with `adeshlang.spec`) |
| `installer/macos/install.sh` | macOS curl-pipe installer, published as `install-macos.sh` |
| `installer/macos/uninstall.sh` | macOS uninstaller |
| `installer/macos/build-pkg.sh` | `.pkg` builder with signing and notarization hooks |
| `installer/macos/build-dmg.sh` | `.dmg` builder with signing and notarization hooks |
| `installer/macos/scripts/choices.xml` | Product distribution: core and toolchain choices, install order |
| `installer/macos/scripts/postinstall` | Core postinstall: symlinks, profile, conditional toolchain install |
| `installer/macos/scripts/toolchain-flag-postinstall` | Writes the toolchain request flag |
| `installer/macos/Install-AdeshLang.command` | Finder-double-clickable offline installer inside the DMG |
| `scripts/update_installed.ps1` | Incremental Windows updater for installed copies |
| `docs/RELEASE.md` | Installer build and release instructions per OS |
