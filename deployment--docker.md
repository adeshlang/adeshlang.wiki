# Docker

AdeshLang ships two production container images built from the repository root: the standard `adeshlang:latest` from `Dockerfile` and the minimal `adeshlang:slim` from `Dockerfile.slim`. Both are multi-stage rust-to-debian images that run as a non-root user and share the same entrypoint, so `adesh`, `adl`, `als`, and `adesh-editor` work unchanged inside a container.

## Image structure

`Dockerfile` has two stages:

- **Builder** (`rust:1-bookworm`): installs build dependencies (`pkg-config`, `libffi-dev`, `clang`, `make`, `gcc`, `g++`), copies `Cargo.toml`, `Cargo.lock`, `build.rs`, `src/`, `als/`, `editor/`, `crates/`, `mobile/`, `benches/`, `lib/`, `installer/`, and the licenses, then runs `cargo build --release --bin adesh --bin adl --bin als --bin adesh-editor --lib` and stages the result into `/opt/adeshlang` (`bin/`, `std/` from `src/stdlib/`, `lib/` with the shared/static runtime, `config/` with `installer/manifests/toolchain-manifest.json`, `licenses/`).
- **Runtime** (`debian:bookworm-slim`): installs runtime and AOT dependencies (`ca-certificates`, `curl`, `git`, `libffi8`, `gcc`, `libc6-dev`, `make`, `procps`), copies `/opt/adeshlang` from the builder, symlinks the four tools into `/usr/local/bin`, copies `scripts/docker/docker-entrypoint.sh` as the entrypoint, creates a non-root `adesh` user (UID/GID 1000) with a `/workspace` workdir, and sets `ADESH_HOME=/opt/adeshlang`. The default command is `repl`.

The entrypoint dispatches on the first argument: no arguments start the REPL (or `adesh --help` when stdin is not a TTY), options and known subcommands (`run`, `repl`, `doctor`, `build`, `check`, `fmt`, `lint`, `test`, `bench`, `doc`, `clean`, `new`, `init`, `info`, `ai`, `toolchain`) run `adesh`, `*.adesh` files run `adesh run`, and the known executables (`adesh`, `adl`, `als`, `adesh-editor`, shells) run directly. Unknown commands `exec` as-is.

The repository root also holds `target-docker-x86_64/` and `target-docker-aarch64/`. These are cargo target directories used by `scripts/release/docker/linux-build.sh`, which sets `CARGO_TARGET_DIR="$root/target-docker-$arch"` so containerized Linux cross builds keep their artifacts away from the host's `target/` tree and from a parallel container building the other architecture. They are gitignored (`.gitignore`) and excluded from the Docker build context (`.dockerignore`).

## The slim variant

`Dockerfile.slim` keeps the two-stage shape but drops what a serverless or CI workload does not need:

- The builder compiles only `--bin adesh --bin adl`; `als` and `adesh-editor` are not built or installed.
- The runtime installs only `ca-certificates` and `libffi8`. The C build tools (`gcc`, `libc6-dev`, `make`) and `curl`/`git`/`procps` are dropped, so AOT native linking and FFI compilation are not available in the slim image.
- The runtime user gets `/bin/sh` instead of `/bin/bash`; there is no `.adl` or `.adesh_cache` home scaffolding.
- The docs put the slim image at roughly 150 MB versus the standard toolchain image.

The `Dockerfile.slim` comment frames it as "Ultra-Slim ... for Microservices & Serverless".

## docker-compose services

`docker-compose.yml` defines three services, all built from `Dockerfile` with the `adeshlang:latest` image tag and the repo mounted at `/workspace`:

| Service | container_name | Command | Use |
| ------- | -------------- | ------- | --- |
| `adesh` | `adesh-cli` | `repl` (stdin/TTY open) | Interactive CLI and REPL session |
| `runner` | `adesh-runner` | `adesh doctor` | Run a script or a health check over the mount |
| `als` | `adesh-lsp` | `als` | Language server for remote container and DevContainer setups |

## Usage

From `Readme.md` and `docs/DOCKER_GUIDE.md` (both verified against the image):

```bash
docker build -t adeshlang:latest .                      # or ./scripts/docker/build.sh
docker run --rm -it adeshlang:latest                    # interactive REPL
docker run --rm -v "$(pwd):/workspace" adeshlang:latest my_script.adesh
docker run --rm adeshlang:latest adesh run -e 'println(40 + 2)'
docker run --rm adeshlang:latest adesh doctor           # verify the environment
docker build -t adeshlang:slim -f Dockerfile.slim .     # slim variant
```

Helper scripts: `scripts/docker/build.sh` / `build.ps1` build the standard image and, when tagged `latest`, the slim image too. `scripts/docker/run.sh` / `run.ps1` run any command in the current directory mounted at `/workspace` (image overridable with `DOCKER_ADESH_IMAGE`). Compose commands: `docker compose run --rm adesh` for the REPL, `docker compose run --rm runner` for the doctor check, and `docker compose up als` for the language server. The guide also documents a DevContainer pattern that points the VS Code extension at `/opt/adeshlang/bin/als`.

## Platform support

The Dockerfiles are architecture-general: the builder stage compiles whatever the target platform needs, and `scripts/release/docker/linux-build.sh` demonstrates official cross builds. Run inside a `rust:1-bookworm` container, it produces the Linux `tar.xz`, `.deb`, and `.rpm` for `x86_64` or `aarch64`, installing the aarch64 cross toolchain (`gcc-aarch64-linux-gnu` and friends) for the ARM target. `scripts/docker/build.sh` builds on the host architecture; for a true multi-arch registry setup, the `--platform` build-arg path applies as usual. The build context is kept lean by `.dockerignore`, which excludes `target/`, `target-docker-*/`, `dist/`, `release/`, `docs_out/`, `downloads_web/`, `.git`, `.env`, `node_modules/`, `.adesh_cache/`, `.adl/`, and logs.

## Key source files

| File | Purpose |
| ---- | ------- |
| `Dockerfile` | Multi-stage standard image (builder + runtime), full toolset plus C build tools |
| `Dockerfile.slim` | Minimal image: `adesh` + `adl` only, no C toolchain |
| `docker-compose.yml` | `adesh`, `runner`, and `als` services |
| `.dockerignore` | Excludes build artifacts and local state from the build context |
| `scripts/docker/docker-entrypoint.sh` | Argument dispatch: REPL, `adesh` subcommands, `.adesh` files, known executables |
| `scripts/docker/build.sh` | Linux/macOS image build helper (builds slim when tag is `latest`) |
| `scripts/docker/build.ps1` | Windows PowerShell image build helper |
| `scripts/docker/run.sh` | Linux/macOS runner helper that mounts the current directory |
| `scripts/docker/run.ps1` | Windows PowerShell runner helper |
| `scripts/release/docker/linux-build.sh` | Containerized Linux cross build using `target-docker-<arch>` |
| `target-docker-x86_64/` / `target-docker-aarch64/` | Cargo target dirs for containerized Linux builds (gitignored) |
| `docs/DOCKER_GUIDE.md` | Quick start, variants, compose, DevContainer, and deployment guide |
