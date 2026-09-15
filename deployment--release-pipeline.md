# Release pipeline

AdeshLang ships releases from GitHub Actions: pushing a `v*` tag (or dispatching the workflow manually) builds the supported host platforms, packages every installer artifact, generates `SHA256SUMS.txt`, and publishes a GitHub release with all assets plus the stable toolchain manifest. A separate workflow keeps the toolchain manifest checksums fresh on a monthly schedule. The human-side process is documented in `docs/RELEASE.md`.

## What triggers a release

`.github/workflows/release.yml` runs on:

- `push` of any tag matching `v*`, and
- `workflow_dispatch` with an optional `tag_name` input that overrides the tag used for the published release.

The workflow pins the destination repository in a workflow-level `ADESH_REPO: adeshlang/adeshlang` variable (a repository-migration note) and runs with a per-ref concurrency group that never cancels an in-progress release. Build and checksum jobs have `contents: read`; only the final publish job requests `contents: write`.

## Build matrix

The `build` job runs on six platform entries with `fail-fast: false` so one platform failure does not cancel the rest:

| Platform | Runner | Kind | Target |
| -------- | ------ | ---- | ------ |
| windows-x86_64 | windows-latest | windows | - |
| windows-aarch64 | windows-latest | windows | `aarch64-pc-windows-msvc` (toolchain target) |
| linux-x86_64 | ubuntu-latest | unix | `x86_64-unknown-linux-gnu` |
| linux-aarch64 | ubuntu-24.04-arm | unix | `aarch64-unknown-linux-gnu` |
| macos-arm64 | macos-14 | unix | `aarch64-apple-darwin` |
| macos-x86_64 | macos-13 | unix | `x86_64-apple-darwin` |

Note that `docs/RELEASE.md` section 7.3 describes this as a five-platform matrix and omits `windows-aarch64`; the workflow itself currently builds six.

## How artifacts are produced

Per-platform steps (each 60-minute timeout, cargo cached via `Swatinem/rust-cache` with a platform shared key):

- **Windows**: `scripts/release/build_windows_dist.ps1` builds `adesh`, `adl`, `als`, `adesh-editor`, and the runtime libraries, stages `dist\windows-<arch>\`, SHA-256 verifies and bundles the AI model, and writes the portable ZIP. The workflow then adds the release-wide `std/`, `config/`, `licenses/`, and `adeshlang.lib` layout and re-packs the archive as `AdeshLang-<version>-<arch>-windows-portable.zip`. Any `toolchain\` folder left by a runner workspace is stripped (never a release payload). Only for `x86_64`: Inno Setup (installed via `choco install innosetup --version=6.4.3` when missing) compiles `installer/windows/installer.iss` into the setup EXE, and WiX v5 (installed via `dotnet tool install --global wix`) builds the MSI and the Burn bundle through `installer/windows/msi/build-msi.ps1` and `installer/windows/bundle/build-bundle.ps1`. Windows ARM64 ships the portable ZIP only.
- **Linux/macOS (unix)**: `scripts/release/package_unix.sh <version> <arch> <os> <target>` builds and stages `dist/`, then the workflow strips the toolchain directory, adds `std/`, `config/`, `licenses/`, and re-packs the `tar.xz`. The manifests are always copied from `installer/manifests/toolchain-manifest.json` and `src/stdlib/`.
- **Linux extras**: `installer/linux/deb/build-deb.sh` and `installer/linux/rpm/build-rpm.sh` run as best-effort steps; missing `dpkg-deb` or `rpmbuild` (installed via `apt-get install -y rpm`) only produces a warning, never a failure. `.deb` and `.rpm` files are copied into `dist/`.
- **macOS extras**: `installer/macos/build-pkg.sh` and `installer/macos/build-dmg.sh` run best-effort, with `ADESH_SIGNING_IDENTITY` and `ADESH_NOTARY_PROFILE` available as secrets for signed, notarized, and stapled artifacts. `.pkg` and `.dmg` files are copied into `dist/`.

Every platform job uploads an artifact group (`release-<platform>`) containing `dist/*.zip`, `*.tar.xz`, `*.deb`, `*.rpm`, `*.pkg`, `*.dmg`, `*.exe`, and `*.msi`, retained for 7 days.

## Checksums and verification

The `checksums` job (ubuntu-latest, `needs: build`) downloads all `release-*` artifact groups, copies `installer/manifests/toolchain-manifest.json` into the set, and writes `SHA256SUMS.txt`. It runs `scripts/release/generate_checksums.ps1` first, then rewrites the file to cover every entry (excluding the checksum files themselves) with SHA-256 via `Get-FileHash`, falling back to `sha256sum`/`sha256` when PowerShell is unavailable. The checksum file is uploaded as its own artifact.

## Assembling the GitHub release

The `release` job (`needs: checksums`, `contents: write`) downloads all artifacts into `dist/`, deletes the duplicate `toolchain-manifest.json` (it is published from the repo path instead), and publishes with `softprops/action-gh-release@v2`:

- `tag_name` is the `workflow_dispatch` input when provided, otherwise the pushed tag name;
- `generate_release_notes: true` drafts the notes from the tag range;
- the asset set is every file in `dist/` plus `installer/manifests/toolchain-manifest.json`, so the manifest is a stable per-release asset that installers can resolve.

```mermaid
flowchart LR
    T["Push tag v* / manual dispatch"] --> B["build job<br/>6-platform matrix"]
    B --> W["windows: dist.ps1 + Inno + WiX MSI/bundle<br/>(portable ZIP for arm64)"]
    B --> U["unix: package_unix.sh -> tar.xz"]
    W --> L["linux extras: .deb + .rpm"]
    U --> M["macos extras: .pkg + .dmg"]
    M --> A1["upload-artifact release-&lt;platform&gt;"]
    L --> A1
    A1 --> C["checksums job<br/>SHA256SUMS.txt"]
    C --> R["release job<br/>softprops/action-gh-release"]
    R --> GA["GitHub release: dist/* + toolchain-manifest.json"]
```

## Keeping the toolchain manifest fresh

`.github/workflows/update-toolchain-manifest.yml` runs on a monthly schedule (`0 4 1 * *`) and on `workflow_dispatch`, with `contents: write` and `pull-requests: write`. Its single job:

1. Reads `installer/manifests/toolchain-manifest.json` and collects every non-empty per-platform component URL.
2. HEAD-checks each URL, then streams a GET to compute the live SHA-256 digest and byte size.
3. Writes only the `sha256` and `size` fields; an explicit safety check fails the run if any URL changed, and dead URLs or download failures exit non-zero with a step-summary report.
4. When the manifest differs, opens a pull request via `peter-evans/create-pull-request@v6` on branch `automation/update-toolchain-manifest` with commit message and title `chore: refresh toolchain manifest checksums`.

This is what keeps the pinned LLVM/MLIR download contract (currently LLVM and MLIR 23.1.1) verifiable even when upstream re-uploads artifacts. See [Toolchain and self-update](systems--toolchain-and-update) for the toolchain resolution and update mechanics.

## The release checklist

`docs/RELEASE.md` documents the manual side of a release:

- **Pre-flight (section 7.1)**: bump the version everywhere (section 7.2), confirm every `sha256` field in `installer/manifests/toolchain-manifest.json` is filled (the update workflow recomputes them), confirm the HuggingFace model repo holds the GGUFs pinned by `ai/models/manifest.json` (or set `ADESH_SKIP_AI_MODEL=1` for a model-less release), and add macOS signing/notarization secrets when desired.
- **Version bump (section 7.2)**: `Cargo.toml` is the source of truth; the checklist also covers `installer/windows/installer.iss`, `installer/windows/msi/Product.wxs`, `installer/windows/bundle/Bundle.wxs`, the hardcoded artifact names in `scripts/release/build_windows_dist.ps1`, `installer/windows/msi/build-msi.ps1`, and `installer/windows/bundle/build-bundle.ps1`, `installer/linux/install.sh` (`VERSION=` and `REPO_URL_BASE`), `installer/linux/deb/build-deb.sh`, `installer/linux/rpm/build-rpm.sh` plus `adeshlang.spec`, `installer/macos/scripts/choices.xml`, and the version badges and headings in `Readme.md` and `docs/README.md`.
- **Tag and push (section 7.3)**: `git tag vX.Y.Z` and `git push origin main --follow-tags`; the workflow then runs to completion in roughly 25-40 minutes.
- **Post-release (section 7.5)**: silent-setup, `msiexec /i`, `apt install ./adeshlang_*.deb`, and `installer -pkg` checks, confirming the binaries on PATH, the bundled AI model active, and the toolchain one command away.
- **Manual fallback (section 7.4)**: if Actions is unavailable, `gh release create vX.Y.Z dist/* --generate-notes` plus a separately generated `SHA256SUMS.txt`.

## Version handling

The current version is **0.3.0**, sourced from `Cargo.toml` and propagated into every artifact name by the packaging scripts. Version and license badge updates are part of the release routine: git history contains commit `bf65d39` ("Update license badge to version 0.3.0") updating the badges in `Readme.md` and `docs/README.md`. Artifacts follow the naming convention `AdeshLang-<version>-<platform>-<arch>.<ext>` plus `adeshlang_<version>_<arch>.deb`, all landing under the gitignored `dist/` directory.

## Key source files

| File | Purpose |
| ---- | ------- |
| `.github/workflows/release.yml` | Tag/dispatch-triggered build matrix, packaging, checksums, and release publish |
| `.github/workflows/update-toolchain-manifest.yml` | Monthly checksum and size refresh of the toolchain manifest via PR |
| `scripts/release/package_unix.sh` | Unix build and staging: `tar.xz`, AI model bundling, deb/rpm hooks |
| `scripts/release/build_windows_dist.ps1` | Windows build and staging: portable ZIP, AI model bundling, Inno hook |
| `scripts/release/generate_checksums.ps1` | SHA-256 checksum helper for the release set |
| `scripts/release/generate_manifest.ps1` | Component zips and a `stable.json` manifest for the downloads site |
| `scripts/release/docker/linux-build.sh` | Containerized Linux cross builds (feeds the matrix when used) |
| `installer/windows/installer.iss` | Inno Setup source for the setup EXE |
| `installer/windows/msi/build-msi.ps1` / `Product.wxs` | WiX MSI production |
| `installer/windows/bundle/build-bundle.ps1` / `Bundle.wxs` | WiX Burn bootstrapper production |
| `installer/linux/deb/build-deb.sh` | Debian package production |
| `installer/linux/rpm/build-rpm.sh` | RPM package production |
| `installer/macos/build-pkg.sh` / `build-dmg.sh` | macOS package and image production |
| `installer/manifests/toolchain-manifest.json` | Pinned toolchain contract published as a release asset |
| `docs/RELEASE.md` | Checklist, per-OS build steps, version bump, and verification guide |
