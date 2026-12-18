# Supply-chain integrity

How the `cote` publish pipeline establishes software supply-chain
integrity — signed, attested, and independently verifiable images — and
how to verify a release. The model is **SLSA Build L2**, mirroring the
[`../flue`](https://github.com/snugmo/flue) reference workflow.

## Starting point (before this work)

`.github/workflows/publish.yaml` built the base image and the three
extensions per-arch, pushed per-arch tags to quay.io, and merged them
into multi-arch manifests with `docker buildx imagetools create` — with
**no signing, no attestations, no SBOMs, and no post-publish
verification**, and third-party actions referenced by **mutable major
tags** (`@v7`, `@v4`). Anyone who pulled `quay.io/snugmo/cote` had no
cryptographic way to confirm it came from this repo. The work below
closed that gap.

The reference implementation is [`../flue`](https://github.com/snugmo/flue)
(`.github/workflows/release.yaml` + `docs/slsa.md`), which is at
**SLSA Build L2** with Sigstore keyless signing, `actions/attest`
provenance, per-artifact SBOMs, and a post-release `verify` job. cote
adopts the same model, adapted to a multi-image, multi-repo-name
publish flow (five manifests under one quay repo, tag-suffixed) and a
dnf-based image (no byte-reproducibility, so L3 is out of reach and not
the target).

## Target state

For each published manifest (base + pi + pi-in-go + goose + xpra), on a release
(tag push):

1. **SLSA build provenance** — one attestation per per-arch digest plus
   one for the merged manifest-list digest, signed with the workflow's
   OIDC identity, stored in GitHub's attestation store *and* pushed to
   the registry next to the manifest (`push-to-registry: true`).
2. **CycloneDX SBOM** — one per per-arch image (scanned from the pushed
   manifest by digest), attested as an in-toto SBOM predicate. syft runs
   directly (not `anchore/sbom-action`, whose hardcoded defaults record
   every RPM-owned file and exceed the 16 MiB SBOM-predicate cap); the
   config keeps only package-location files, so the raw-downloaded
   binaries stay hashed while the RPM payload file lists are dropped.
   The merge jobs write that config inline (they do not check out the
   repo); `.github/syft.yaml` is the documented source of truth it is
   kept in sync with.
3. **Sigstore keyless signature** — `cosign sign --recursive` on the
   merged manifest-list digest, so the list *and* each per-arch child
   carry a signature bound to this workflow's identity.

Plus, for every run (release or dev):

4. **Pinned actions** — every `uses:` pinned to a full commit SHA with
   the tag in a trailing comment; re-pinning is a deliberate review.
5. **`persist-credentials: false`** on checkouts — no job pushes to the
   git remote, so the token never sits in `.git/config`.
6. **Least-privilege permissions** — each job declares only what it
   needs (`id-token: write` + `attestations: write` only where we sign /
   attest).

And a final gate:

7. **A `verify` job** that re-resolves what was actually published
   (digest from the registry tag) and checks every signature and
   attestation against the pinned keyless identity
   (`publish.yaml@refs/tags/<tag>`, issuer
   `https://token.actions.githubusercontent.com`). If anything is
   missing, tampered, or signed by a different identity, the release
   fails. This is a regression test over the whole chain, not a
   one-time check.

### Dev builds (`workflow_dispatch`)

Signing and attestation are **release-only**, gated on the existing
`is-release` output. A `workflow_dispatch` build publishes unsigned,
unattested images (as today) so a dev build can never touch a release
provenance record. The `verify` job likewise runs only on tag pushes.
This keeps the release-grade guarantees clean and means a dev build can
be re-run without polluting the attestation store.

## Why not SLSA L3

L3 requires a hardened build platform where the user-defined build steps
cannot influence the provenance-signing identity, plus reproducible
builds. cote's image is a dnf-based toolchain assembled from ~29 pinned
binaries downloaded at build time — it is not byte-reproducible, and the
build logic is inline in `publish.yaml`. flue's `docs/slsa.md` is explicit
that L3 is "a deliberate project, not a flag flip" even for a
single-binary Go project. **L2 is the correct, honest target for cote**;
the `verify` job enforces it on every release. L3 (a separate-trust-domain
signer via `slsa-framework/actions`) is noted as future work, not planned
here.

## Action pins (verified 2026-12-15)

Every SHA below was resolved against the upstream repo and cross-checked
against flue's existing pins. Re-resolve on any re-pin.

| Action | Tag | Commit SHA |
| --- | --- | --- |
| `actions/checkout` | v7 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `docker/setup-buildx-action` | v4 | `f87e5991a6d7451dcb8d9637bfbc97413f497069` |
| `docker/login-action` | v4.8.0 | `8aa5831fb8d48d8f76594c7ddde61ae58019f550` |
| `docker/build-push-action` | v7 | `c3c9e263c25d99ce0380d002d59b67737d91b0dc` |
| `actions/attest` | v4 | `1e69f48acb82d1966a394da916b4c1698aa569d6` |
| `sigstore/cosign-installer` | v4.1.4 | `881c63bd87e38389154debd8331404ce7ca8a3ab` |

> Note: the SBOMs are no longer produced by `anchore/sbom-action` — that
> action was dropped from the workflow when the SBOMs outgrew the 16 MiB
> SBOM-predicate cap, and syft now runs directly (see above). syft itself
> is not a GitHub action: the merge jobs download the release tarball for
> the version pinned in `base-image/Containerfile` (`ARG SYFT_VERSION`),
> verify its SHA-256 against the upstream `checksums.txt`, and run it with
> the config inlined in the workflow (kept in sync with
> `.github/syft.yaml`, which documents the rationale). The same
> mutable-tag hazard that motivates pinning the actions above applies to
> the syft download, hence the pinned version and hash.

## How it was built (commit sequence)

Each step was a logically contained commit that left the workflow valid.

1. **🔒 ci: pin every action to a commit SHA and drop checkout
   credentials.** Pure refactor — no behavior change. Pin all existing
   `uses:` to the SHAs above; add `persist-credentials: false` to the
   three checkouts. `git diff` shows only `uses:`/`with:` line changes.

2. **🔏 ci: sign and attest the published images.** Add
   `id-token: write` + `attestations: write` to the merge jobs (the
   jobs that own the merged digests), install cosign, and — gated on
   `is-release` — generate per-arch SBOMs (syft), attest provenance +
   SBOM for each per-arch digest and each merged list digest, and
   `cosign sign --recursive` the merged list. Build jobs keep
   `provenance: false` / `sbom: false` (we attest explicitly instead, so
   build-push-action does not emit a competing attestation manifest that
   would complicate `imagetools` merging — the same reason the flags are
   off today).

3. **🔍 ci: add a post-release verify job.** Re-resolve each published
   manifest from its registry tag and verify the signature, provenance
   attestation, and SBOM attestation against the pinned keyless identity.
   Runs only on tag pushes (`github.ref_type == 'tag'`). Fails the
   workflow if any check fails.

4. **📝 docs: document the supply-chain guarantees.** Correct the stale
   "`provenance: false` … complicate imagetools merging" rationale in
   `docs/base-image.md` (attestations attach to digests *after* the
   merge; they do not interfere with `imagetools create`), describe the
   new signing/attestation/verify flow in `docs/base-image.md` and the
   AGENTS.md CI section, and add consumer-facing verify commands. This
   doc sync is part of the change, per the repo's own discipline.

5. **🔧 ci: generate the SBOMs with syft directly, under the 16 MiB
   attestation cap.** The first release run with the new pipeline failed
   at the SBOM-attestation step: `actions/attest` caps SBOM predicates at
   16 MiB and the base image's CycloneDX document was ~20 MB, because
   syft's default file-metadata selection plus its default
   package-file-ownership relationships record every file the 641 RPMs
   claim (~44k files, SHA-1 + SHA-256 each). `anchore/sbom-action`
   hardcodes those defaults, so the workflow now downloads syft directly
   (pinned version, SHA-256-verified) and runs it with a config that
   keeps only package-location files — the raw-downloaded binaries —
   dropping the RPM payload file lists. Result: ~8 MB per image with
   every binary download still hashed.

6. **🐛 ci: backport two fixes from the flue release runs.** flue hit
   two issues getting its own SBOM/attestation pipeline working that
   also applied here: syft's registry source refuses an arm64-only child
   digest on an amd64 runner (both merge jobs now pull the arm64 child
   into the local docker daemon first), and cosign v3 dropped
   `verify --recursive` (the verify job now checks the list digest and
   each per-platform child explicitly). The syft config is written
   inline in the merge jobs, which do not check out the repo;
   `.github/syft.yaml` stays the documented source of truth.

## Verifying a release (consumer-facing)

A customer can confirm an image came from this repo's `Publish` workflow
and inspect its contents. Substitute the tag (e.g. `0.47.0`) and the
image you pulled.

**Signature** (cosign, keyless — pins the signing workflow identity):

```sh
cosign verify \
  --certificate-identity \
    "https://github.com/snugmo/cote/.github/workflows/publish.yaml@refs/tags/v0.47.0" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --recursive \
  quay.io/snugmo/cote:0.47.0-base
```

`--recursive` checks the manifest list and each per-arch child.

**Provenance + SBOM** (GitHub attestation store — no registry access
needed beyond the digest):

```sh
# Resolve the digest the tag points at, then verify both predicates.
gh attestation verify \
  oci://quay.io/snugmo/cote@sha256:<list-digest> \
  --repo snugmo/cote \
  --signer-workflow snugmo/cote/.github/workflows/publish.yaml \
  --predicate-type https://slsa.dev/provenance/v1

gh attestation verify \
  oci://quay.io/snugmo/cote@sha256:<child-digest> \
  --repo snugmo/cote \
  --signer-workflow snugmo/cote/.github/workflows/publish.yaml \
  --predicate-type https://cyclonedx.org/bom
```

The SBOM predicate binds to each per-arch **child** digest (that is where
the SBOM attestations are attached), so resolve a child digest — not the
list — for the SBOM check. The `verify` job in the workflow runs exactly
these checks on every release and fails the release on any mismatch.

## Out of scope / future work

- **SLSA L3** (separate-trust-domain signer). Organizational change, not
  YAML; revisit deliberately.
- **Signing the annotated git tag** itself (the release notes live in the
  tag message). A GPG/SSH-signed tag or a cosign-signed blob of the tag
  message would close that loop; orthogonal to the image pipeline.
- **GitHub Releases** as a distribution surface (cote publishes images
  to quay only; flue also cuts a GitHub Release with signed binaries —
  cote has no standalone binaries to sign).
- **Reproducible builds** — not achievable for a dnf-assembled image.
