# Deployment

AdeshLang reaches users through four channels: per-OS installers built from `installer/`, Docker images built from the root `Dockerfile`, an automated release pipeline in `.github/workflows/`, and two web properties (`docs-website/` and `web_editor/`) deployed to Vercel. This section covers how a new version moves from a git tag to a downloadable package.

## Installers

`installer/` holds the packaging sources for Windows, Linux, and macOS. Every installer carries the same payload: the `adesh` CLI, the `adl` package manager, the `als` language server, the `adesh-editor` TUI editor, the standard library, and the bundled AI model. The native LLVM/MLIR toolchain is never shipped; it is downloaded at install time and SHA-256 verified. See [Installers](deployment--installers).

## Docker

The multi-stage `Dockerfile` produces an `adeshlang:latest` image with the full toolset, and `Dockerfile.slim` produces a minimal `adeshlang:slim` for microservices and CI. `docker-compose.yml` wires up an interactive REPL, a runner, and the language server. See [Docker](deployment--docker).

## Release pipeline

Pushing a `v*` tag triggers `.github/workflows/release.yml`, which builds six platform targets, produces every installer artifact plus checksums, and publishes a GitHub release. A companion workflow keeps the toolchain manifest checksums fresh. See [Release pipeline](deployment--release-pipeline).

## Web properties

- `docs-website/` is the Docusaurus documentation site (TypeScript config in `docs-website/docusaurus.config.ts`, deployment config in `docs-website/vercel.json`), the main user-facing language documentation.
- `web_editor/` is a static in-browser editor (React + Monaco with a WASM interpreter build) with its own `web_editor/vercel.json` deployment config.

Both deploy to Vercel independently of the installable releases. See [Web editor](apps--web-editor) for the editor itself.

## Key source files

| File | Purpose |
| ---- | ------- |
| `installer/manifest.json` | Schema-1 platform map: per-OS artifact names, architectures, toolchain majors, OS requirements |
| `installer/manifests/toolchain-manifest.json` | Schema-2 toolchain contract: pinned LLVM/MLIR URLs plus SHA-256 and size per platform |
| `Dockerfile` / `Dockerfile.slim` | Standard and minimal production images |
| `docker-compose.yml` | REPL, runner, and language server services |
| `.github/workflows/release.yml` | Tag-triggered build, checksum, and publish workflow |
| `.github/workflows/update-toolchain-manifest.yml` | Monthly toolchain checksum refresh |
| `docs/RELEASE.md` | The step-by-step release engineering guide |
| `docs/DOCKER_GUIDE.md` | Docker usage and containerization guide |
| `docs-website/vercel.json` | Docusaurus site deployment config |
| `web_editor/vercel.json` | Web editor deployment config |
