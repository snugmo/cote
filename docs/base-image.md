# Base Image Build Reference

> **On-demand reference** — read when building or editing `base-image/`. The always-relevant facts (no IDEs, Fedora 45, non-root UID 1000) live in [AGENTS.md](../AGENTS.md); the deep build mechanics live here.

## Containerfile architecture

The Containerfile is structured as **per-arch download stages → parallel install stages → `FROM scratch` artifact stages → a single final assembly**.

Per-arch release assets download only the selected arch: each tool has `FROM scratch AS <tool>-download-amd64` and `FROM scratch AS <tool>-download-arm64` stages (one `ADD` to a canonical `/download/<name>` destination each) and a `FROM <tool>-download-${TARGETARCH} AS <tool>-download` selector. buildah expands the global `ARG TARGETARCH` in that selector to pick exactly one of the two stages, so a cache-miss build only downloads the selected arch.

The final stage assembles everything from the `# EXTRAS` block: each tool contributes a `FROM scratch AS <tool>-artifacts` stage, and the final stage pulls them in with `COPY --link --from=<tool>-artifacts / /` next to the other toolchains.

## Facts

- **No IDEs** — IDEs and AI agents are Devfile components or extension images, never baked into the base image.
- Based on **Fedora 45** (`registry.fedoraproject.org/fedora:45`) — not UBI.
- Runs as non-root user `user` (UID 1000) to match DevWorkspaces security defaults.
- Uses `dnf` (not `microdnf`) for package installs; always `dnf clean all` after installs to keep layers small.
- **Toolchain includes**: GCC, Clang/LLVM, Go 1.27.5, Rust (via rustup + rust-analyzer + cargo-binstall), Node.js 26, Python 3, Java (Temurin 25 JDK), Maven, Crush CLI, SimpleX Chat CLI, nono, syft, grype, lola, buzz CLI (`buzz`, from a pinned `block/buzz` commit via `cargo install --git` — not on crates.io), ast-grep, plus LSP servers (`gopls`, `golangci-lint-langserver`, `typescript-language-server`, `pyright`, `pyrefly`, `ruff server`, `yaml-language-server`, `marksman`, `helm-ls`, `tofu-ls`, `protols`, `bash-language-server`, `dockerfile-language-server`, `clangd`, `rust-analyzer`), Go tooling installed with `go install` and version-pinned (`golangci-lint`, `govulncheck`, `actionlint`), and container tooling (`podman`, `buildah`, `skopeo`, `bubblewrap`, `fuse-overlayfs`, plus the Docker CLI stack: `docker`, `docker buildx`, `docker compose`, `buildkitd`/`buildctl`, `containerd`, `crun`, `runc`, `rootlesskit`, `tini-static`, `catatonit`).
- LSP servers are installed globally so they are available to any IDE component without reinstallation.
- Go version is controlled by `ARG GO_VERSION=1.27.5` — override at build time if needed.
- Bun binary is copied from `oven/bun` distroless OCI image (pinned by sha256 digest).
- `ENTRYPOINT` is `/usr/local/bin/cote-entrypoint`, a small trampoline that `exec`s `catatonit` (`/usr/libexec/podman/catatonit`, the `catatonit` package): with no command it runs `catatonit -P` — a pause container that idles with no child process, so the container stays alive for `exec` — and with a command it runs `catatonit -- <command>` for zombie reaping and signal forwarding.
- Subuid/subgid ranges (2000–65000) are configured on the `user` account to enable **rootless buildah/podman inside the container**.
- All binary downloads are verified as far as possible: where upstreams publish SHA-256s, the download itself is an `ADD --checksum=sha256:…` in the Containerfile; otherwise cosign signatures or SLSA provenance — not all upstreams provide cryptographic signatures.

## Local builds

Publishing happens exclusively through the `Publish` workflow (next section). For iterating on the Containerfile, build locally with podman or buildah (both rootless, no Docker daemon):

```bash
# Base image (the Containerfile expects the repo root as build context)
podman build -f base-image/Containerfile -t cote-base .

# An extension — build the base first (or point --build-arg BASE_IMAGE at a
# published base tag)
podman build -f extensions/goose/Containerfile -t cote-goose \
    --build-arg BASE_IMAGE=cote-base extensions/goose
```

The `# syntax=docker/dockerfile:1` line is a BuildKit directive that podman/buildah ignore; the Containerfiles must stay parseable by both (see *CI publishing* below).

## CI publishing (quay.io)

The `Publish` workflow (`.github/workflows/publish.yaml`) is the source of truth for publishing images. On a `vX.Y.Z` tag push (or a manual workflow_dispatch run) it builds the base image and all four extension images for `linux/amd64` and `linux/arm64` and publishes them to the single `quay.io/snugmo/cote` image repo as multi-arch manifests, extensions distinguished by a tag suffix (`-pi`, `-pi-in-go`, `-goose`, `-xpra`).

- Each arch builds **natively** on a matching GitHub-hosted runner (`ubuntu-26.04` for amd64, `ubuntu-26.04-arm` for arm64) — no qemu cross-emulation, so the dnf-heavy base stage runs at native speed. (ARM64 GitHub-hosted runners are free for public repos; for private repos they require ARM billing/credits or a Team/Enterprise plan.)
- Each arch push produces a per-arch tag — `cote:<v>-base-<arch>` for the base image, `cote:<v>-<name>-<arch>` for extensions; extension images pull the matching per-arch base image, so they only depend on the base builds — and a final job merges the two per-arch images into the multi-arch manifest with `docker buildx imagetools create`.
- A tag push publishes `<v>-base` / `<v>` and moves the `latest` / `latest-base` pointers; manual runs publish the git-describe version without touching `latest`, so a dev build can never clobber a release pointer.
- Required repository **variables**: `REGISTRY_SERVER` (`quay.io`), `REGISTRY_NAMESPACE` (`snugmo`); required **secrets**: `REGISTRY_USERNAME`, `REGISTRY_PASSWORD` (a quay.io robot account with write access to the `cote` image repo).
- Every action is pinned to a commit SHA (tag in a trailing comment) and the checkouts use `persist-credentials: false`; re-pinning is a deliberate, reviewed change. See [supply-chain.md](supply-chain.md) for the full integrity model.
- `docker/build-push-action` runs with `provenance: false` / `sbom: false` — attestations are **not** emitted by the builder. They are generated explicitly in the merge jobs against the pushed digests, so no build-time attestation manifest interferes with the `imagetools create` merge (the merge copies existing manifests into a new index; attestations attach to digests afterward and do not affect it).
- **Release supply-chain integrity (SLSA Build L2)** — on a tag push, each merge job signs and attests the published manifests: Sigstore keyless `cosign sign --recursive` on the merged manifest list (covering the list and each per-arch child), `actions/attest` SLSA build-provenance for the list and each per-arch digest, and a CycloneDX SBOM (syft) attested per per-arch digest — all stored in GitHub's attestation store and pushed to the registry. A `verify` job then re-resolves what was published and checks every signature/attestation against the pinned workflow identity, failing the release on any mismatch. Dev builds (`workflow_dispatch`) publish unsigned/unattested. Full model, action pins, and consumer verify commands: [supply-chain.md](supply-chain.md).
- All five Containerfiles lead with `# syntax=docker/dockerfile:1`, which tells BuildKit to pull the latest stable Dockerfile frontend instead of its bundled default — the minimum frontend version that supports `COPY --link` is 1.4, and the major-only tag keeps us on the current stable without manual bumps. podman/buildah ignore the directive and use their own parser, so the same file must stay buildable by **both** — keep it free of tool-specific syntax. `COPY --link` is the one flag both parsers accept: undocumented in the Dockerfile reference, in BuildKit it performs a data copy rather than a snapshot merge (moby/buildkit#7375, fine at release-build frequency), and in buildah support landed after v1.32 (buildah#5096).

## Devfiles

- **`devfiles/devfile.yaml`** — the reusable end-user template (Devfile schema `2.2.0`). The `tools` container mounts source and provides the shared toolchain; IDE components are commented out by default (uncomment per-team). Env vars (`GOPATH`, `CARGO_HOME`, `RUSTUP_HOME`, `JAVA_HOME`, `PATH`) are baked into the image, so no `env` block is needed. Persistent volumes (`tools-cache`, `tools-local`) survive pod restarts for pip/npm/cargo caches. The `image` field defaults to `quay.io/snugmo/cote:latest-base`. The commands section includes `run-tests` (placeholder) and `rebuild-base-image` (runs buildah inside the workspace).
- **`.devfile.yaml`** — the self-hosting devfile: opens this repo itself as a workspace and references the pre-built base image at `quay.io/snugmo/cote:0.47.0-base` (bump the tag when a new base image is released). Use it to iterate on the repo configuration inside a live workspace.

## Verifying Artifact Stages

After changing `COPY` directives in artifact stages, verify they capture all needed files:

1. **Build each install stage as a tagged image:**

   ```bash
   buildah build --isolation chroot --layers --target base -t diff-base -f Containerfile .
   buildah build --isolation chroot --layers --target nodejs-install -t diff-nodejs -f Containerfile .
   # ... repeat for each install stage
   ```

   `--isolation chroot` is required for nested container builds. `--layers` reuses cached base layers.

2. **Diff each install image against the base:**

   ```bash
   BASE=$(podman inspect diff-base --format '{{.Id}}')
   podman diff diff-nodejs "$BASE" > nodejs_added.txt
   ```

   Filter to `^A ` (Added) lines to see only new files. Extract unique directory prefixes with:

   ```bash
   grep '^A ' nodejs_added.txt | sed 's/^A //' | awk -F/ '{if(NF>=3) print "/"$2"/"$3; else print $0}' | sort -u
   ```

3. **Cross-reference** the output against `COPY` directives in the artifact stages to find missing files.

Note: local nested `buildah`/`podman` builds inside a DevWorkspaces workspace may fail with `potentially insufficient UIDs or GIDs available in user namespace` (e.g. unpacking cosign's `nonroot` user, UID 65532). That is a rootless subuid-range limitation of the workspace environment, not a Containerfile bug. A full in-workspace build and push to `example.io/agentic` has succeeded (v0.16.0 on 2026-09-08), so running the whole build inside a live workspace is reasonable; for edge failures, the CI build with full subuid ranges is the source of truth.
