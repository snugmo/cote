# Goose Coding Agent Extension

Installs the [goose](https://goose-docs.ai) CLI ([aaif-goose/goose](https://github.com/aaif-goose/goose)) on top of the cote base image.

Goose is an extensible, local-first AI agent framework: an inspector TUI, a CLI with recipes and extensions, subagents, scheduling, and a remote ACP server (`goose serve`) that editors like Zed and VS Code — and the goose Desktop app — can attach to. This image is the harness image for the Buzz-driven agent-in-cluster architecture (see the dev-agents repo).

Installed from the official GitHub release tarball (`goose-<arch>-unknown-linux-gnu.tar.gz`, dynamically linked against glibc/libstdc++ — both present in the Fedora 45 base). The release publishes no SHA-256 checksums, so the Containerfile pins per-arch checksums computed from the downloaded tarballs (same approach as pi-in-go).

## Build

```bash
# Build locally
./extensions/goose/build.sh

# Build and push
./extensions/goose/build.sh push <registry>
```

### Environment Variables

| Variable         | Default                | Description          |
| ---------------- | ---------------------- | -------------------- |
| `DEV_REGISTRY`   | `quay.io/snugmo`        | Target registry      |
| `DEV_IMAGE_NAME` | `cote-goose`     | Image name           |
| `DEV_VERSION`    | git tag                | Image tag            |
| `DEV_BASE_IMAGE` | auto                   | Base image reference |

## Usage in Devfile

Replace the `tools` container image:

```yaml
components:
  - name: tools
    container:
      image: <registry>/cote:<tag>-goose
```

## Quick Start

```bash
# Interactive inspector TUI (first run asks for provider configuration,
# or set GOOSE_PROVIDER / GOOSE_MODEL and the provider's API key env var)
goose run

# Non-interactive
goose run -t "Summarize the changes in this repo"
```

Unlike the Pi extensions, no provider or model is baked in — point goose at a provider with env vars or `goose configure`, and provision credentials via a Secret/ConfigMap (the dev-agents pod-side config in `configs/goose/` is the template).

## Remote sessions (ACP)

`goose serve` exposes the agent over ACP for remote attachment:

```bash
goose serve --platform desktop --host 0.0.0.0 --port 3000 --tls
```

The goose Desktop app (and ACP-speaking editors) connect with `GOOSE_EXTERNAL_BACKEND=true` and `GOOSE_EXTERNAL_BACKEND_URL`; see the upstream remote-server guide. This is the interactive-steering path of the in-cluster agent design.

## Configuration

Goose keeps config in `~/.config/goose/` and data in `~/.local/share/goose/` (created on first run; `GOOSE_PATH_ROOT` relocates all of it if a deployment needs fixed paths). Recipes and extensions can be loaded from a directory mounted into the pod — the dev-agents repo's `agents/` and `skills/` trees are designed to land there.