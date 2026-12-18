# Extensions Reference

> **On-demand reference** — read when working on an extension image under `extensions/`. Extensions build on top of the base image to add specific capabilities without polluting the base. Each extension has its own `Containerfile` and `README.md`. Extensions keep the base lean while enabling agent-ready workspaces when needed.

**To use an extension, replace the `tools` container image in your Devfile with the extension image reference.**

## Available extensions

- **Pi Coding Agent** (`extensions/pi/`) — Installs the [Pi coding agent](https://pi.dev) ([earendil-works/pi](https://github.com/earendil-works/pi)) from the official npm package (`@earendil-works/pi-coding-agent`) with `--ignore-scripts`. Terminal coding agent with interactive TUI, print, RPC, and SDK modes. Bakes in the keyless `example` provider (`https://llm.example.com/v1`, model `qwen3.8-27b`) as the default LLM in `~/.pi/agent/models.json` + `settings.json`. Its CI build pulls the per-arch base image the workflow builds first.
- **PiG (Pi in Go)** (`extensions/pi-in-go/`) — Installs [PiG](https://pi-in-go.dev/) ([Pi-in-Go/PiG](https://github.com/Pi-in-Go/PiG)), a faithful Go implementation of the Pi coding agent, from the official GitHub release (`pig-<version>-linux-<arch>.tar.gz` plus the `pig-acp` ACP adapter, statically linked binaries — no npm install step and no Node runtime needed unless running TypeScript extensions) with interactive TUI, print/JSON, RPC, ACP, and Go SDK modes; extensions in Go, Rust, Python, or Node, plus Piglets. Bakes in the keyless `example` provider (`https://llm.example.com/v1`, model `qwen3.8-27b`) as the default LLM in `~/.config/pig/agent/models.json` + `settings.json`. Its CI build pulls the per-arch base image the workflow builds first.
- **Goose** (`extensions/goose/`) — Installs the [goose](https://goose-docs.ai) coding agent CLI ([aaif-goose/goose](https://github.com/aaif-goose/goose)) from the official GitHub release (`goose-<arch>-unknown-linux-gnu.tar.gz`, dynamically linked against glibc/libstdc++ — present in the Fedora 45 base). The release publishes no checksums, so the Containerfile pins per-arch SHA-256s computed from the downloaded tarballs (same approach as pi-in-go). No provider or model is baked in — configure via `goose configure` or `GOOSE_PROVIDER`/`GOOSE_MODEL` env plus a Secret; `goose serve` exposes a remote ACP server that goose Desktop and ACP-speaking editors attach to. This is the harness image for the Buzz-driven agent-in-cluster architecture (orchestration configs live in the dev-agents repo). Its CI build pulls the per-arch base image the workflow builds first.
- **Xpra Remote X11 Desktop** (`extensions/xpra/`) — Installs the [Xpra](https://xpra.org) server (Fedora package, with its headless Xorg/Xdummy + xauth deps) plus X11 desktop support (`xorg-x11-server-Xvfb`, `xset`, `xinput`, `xorg-x11-fonts-Type1`, `openbox`, `xterm`, `kitty`) and the [xpra-html5](https://github.com/Xpra-org/xpra-html5) browser client, installed from the upstream git repo at a pinned commit into `/usr/share/xpra/www` (not on PyPI). The `xpra-desktop` launcher starts a daemonized `start-desktop` session (Xdummy by default, `--xvfb` for Xvfb) running openbox and xterm, served on a TCP/WebSocket port with the HTML5 client — a headless container desktop usable from any browser or a native `xpra` client. The image's `CMD` is the `xpra-entrypoint` script: with no arguments it serves an empty X11 desktop (openbox) on a TCP/WebSocket port for the container's lifetime, and with arguments it runs the command as the container's foreground process inside a daemonized session (its stdout/stderr go to the container logs and its exit code becomes the container's). Its CI build pulls the per-arch base image the workflow builds first.

## Build & publish

The `Publish` workflow (`.github/workflows/publish.yaml`) is the canonical — and only — publish path: it builds the base image and all four extensions for `linux/amd64` + `linux/arm64` and pushes multi-arch manifests to quay.io (see AGENTS.md → *CI Publishing*).

For local iteration, build with podman or buildah:

```bash
podman build -f base-image/Containerfile -t cote-base .
podman build -f extensions/<name>/Containerfile -t cote-<name> \
    --build-arg BASE_IMAGE=cote-base extensions/<name>
```

CI passes the base image as `--build-arg BASE_IMAGE` (the per-arch base tag built by the workflow); locally, point it at your locally built base or a published tag.

## Credentials / gotchas

- **Pi credentials**: The baked-in `example` provider (`qwen3.8-27b`) needs no API key, so `pi` works out of the box. For any other provider, pre-populate an env var (e.g. `ANTHROPIC_API_KEY`) via a ConfigMap/Secret, or run `pi` and use `/login`. Set `PI_OFFLINE=1` to silence startup network calls (update check, telemetry) in air-gapped workspaces.
- **PiG credentials**: The baked-in `example` provider (`qwen3.8-27b`) needs no API key, so `pig` works out of the box. For any other provider, pre-populate an env var (e.g. `ANTHROPIC_API_KEY`) via a ConfigMap/Secret, or run `pig` and use `/login`. Set `PIG_OFFLINE=1` (or `PI_OFFLINE=1`) to silence startup network calls (update check, model-catalog fetch) in air-gapped workspaces.
- **Goose credentials**: no provider or model is baked in — goose needs configuration before it runs. Set `GOOSE_PROVIDER`/`GOOSE_MODEL` (or run `goose configure`) and provide the provider's API key via env (a Secret in the pod, or `~/.config/goose/secrets.yaml`). Unlike Pi/PiG there is no keyless default to fall back on.
- **PiG `pig-standard` is deliberately not installed**: each PiG release also ships a `pig-standard-<v>-<os>-<arch>` asset, which is a *Piglet Binary* — stock PiG with four extensions fused into it (`piglogin`, `bunruntime`, and the `pigrunner` / `angrypigs` terminal games). It replaces `pig` rather than sitting beside it, and reports `build: dev` with a `pigletRelease` identity, so shipping it next to `pig` would leave two binaries both claiming to be PiG with different compositions. This image ships the plain `pig` plus the `pig-acp` adapter only.
