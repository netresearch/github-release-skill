<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Supply Chain Security

## Overview

Modern releases require more than just a tarball. Supply chain security ensures consumers can verify the provenance, integrity, and composition of released artifacts. This reference covers the key components; delegate detailed implementation to the `enterprise-readiness` skill.

## SLSA Provenance Levels

[SLSA](https://slsa.dev/) (Supply-chain Levels for Software Artifacts) defines four levels of increasing assurance:

| Level | Requirements | What It Proves |
|-------|-------------|---------------|
| **L0** | No provenance | Nothing — the default |
| **L1** | Provenance exists and is signed | The build process generated provenance metadata |
| **L2** | Hosted build service, signed provenance | A specific build service produced the artifact |
| **L3** | Hardened build platform, non-falsifiable provenance | The build was isolated and tamper-resistant |

### GitHub Actions and SLSA

GitHub Actions natively supports SLSA L1 via `actions/attest-build-provenance`. L2+ requires the [slsa-framework/slsa-github-generator](https://github.com/slsa-framework/slsa-github-generator) reusable workflows that run in isolated, hardened runners.

**The generic generator cannot run under `sha_pinning_required`.** Its own workflow calls four nested actions by tag — `detect-workflow-js@v2.1.0`, `generate-builder@v2.1.0`, `secure-download-artifact@v2.1.0`, `secure-builder-checkout@v2.1.0`, read out of `generator_generic_slsa3.yml` at `v2.1.0`, which is the latest release (2025-02-24). A repository or organisation with the SHA-pinning ruleset on rejects the run at the first of them: `detect-workflow-js@v2.1.0 is not allowed … must be pinned to a full-length commit SHA`. Pinning the generator's own `uses:` line to a SHA does not help, because the rejected references are inside it, and the generator refuses to run from a SHA anyway. Upstream knows: [slsa-github-generator#4440](https://github.com/slsa-framework/slsa-github-generator/issues/4440) ("Actions must be pinned to a full-length commit SHA") is open. `github-project`'s `references/security-config.md` reaches the same conclusion from that issue; this page states it for the release flow.

Where that ruleset is on — it is, organisation-wide, at Netresearch — use `actions/attest-build-provenance` and drop the L3 claim. The attestation it issues is GitHub-signed, verifiable with `gh attestation verify <artifact> --repo owner/repo`, and covers the same subject; what it does not carry is the isolated-builder guarantee that the level is about. State the level you actually reach rather than the one the workflow was named after.

## Sigstore / Cosign Keyless Signing

[Sigstore](https://sigstore.dev/) enables keyless signing — no long-lived signing keys to manage.

### How it works

1. CI authenticates via OIDC (GitHub Actions identity token)
2. Sigstore issues a short-lived certificate bound to the workflow identity
3. The artifact is signed with the ephemeral key
4. The signature and certificate are recorded in the Rekor transparency log
5. Consumers verify against the transparency log — no key distribution needed

### Signing in CI

```yaml
- uses: sigstore/cosign-installer@v3
- run: |
    cosign sign-blob --yes \
      --oidc-issuer https://token.actions.githubusercontent.com \
      --bundle artifact.tar.gz.sigstore.json \
      artifact.tar.gz
```

### Output extension matters for OSSF Scorecard

**Use `.sigstore.json` for the cosign bundle output, NOT cosign's default `.bundle`.**

OSSF Scorecard's [Signed-Releases](https://github.com/ossf/scorecard/blob/main/docs/checks.md#signed-releases) check pattern-matches release-asset filenames against a fixed allowlist of signature extensions:

- `.sig`
- `.asc`
- `.minisig`
- `.sigstore`
- `.sigstore.json`
- `.intoto.jsonl`

The `.bundle` extension that `cosign sign-blob --bundle` writes by default is **not** on that list, so cosign-signed releases that use `.bundle` are reported as unsigned (`Signed-Releases` score `0/10`).

**The bytes inside the file are identical** — cosign's bundle format IS the Sigstore bundle JSON. Only the filename matters for tooling detection. `cosign verify-blob --bundle file.sigstore.json` works exactly the same as `--bundle file.bundle`.

**Concrete fix in a workflow:**

```yaml
# Wrong — Scorecard sees this as unsigned
cosign sign-blob --yes "$file" --bundle "${file}.bundle"

# Right — Scorecard recognizes this as signed
cosign sign-blob --yes "$file" --bundle "${file}.sigstore.json"
```

**Past releases cannot be retroactively fixed.** Releases published with immutable releases switched on cannot have their assets renamed or replaced, so that is not possible on already-published releases there (check the `immutable` field of the release). Only future releases benefit from the fix. Scorecard averages the Signed-Releases score over the **last 4 releases**, so the score climbs gradually as new releases ship.

Reference upstream change for the netresearch shared workflows: [netresearch/typo3-ci-workflows#84](https://github.com/netresearch/typo3-ci-workflows/pull/84) — applied to both `release.yml` and `release-typo3-extension.yml`.

### Verification

```bash
cosign verify-blob \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp "github.com/org/repo" \
  --bundle artifact.tar.gz.sigstore.json \
  artifact.tar.gz
```

### Verifying a release built by a reusable workflow — `--signer-workflow` is required

When the release is built by a **reusable** workflow (`uses: org/.github/.github/workflows/release-*.yml@main`), keyless signing carries the *reusable workflow's* identity (its `job_workflow_ref`), NOT the calling repository's. The certificate SAN is `org/.github/.github/workflows/release-go-app.yml@refs/heads/main`, not the consumer repo.

Consequences:

- `gh attestation verify <artifact> --repo <consumer>` **fails** with a terse `Error: verifying with issuer "sigstore.dev"`. `--repo` names the artifact's repository, not the signer. You must add `--signer-workflow <org>/.github/.github/workflows/release-go-app.yml` (or `--signer-repo <org>/.github`). Same for `oci://` container attestations.
- `cosign verify-blob` must pin `--certificate-identity-regexp` to the reusable workflow, e.g. `^https://github\.com/org/\.github/\.github/workflows/release-go-app\.yml@` — a loose `https://github.com/org/.*` accepts a signature from any workflow in any repo of that org.

The instructions a CI-appended "Verify your download" block emits must reflect this. If the block hands out `gh attestation verify --repo <consumer>` without `--signer-workflow`, every user who follows it gets a verification failure on a perfectly valid artifact (and may conclude it is compromised). Fix the emitting workflow at the source (`golib-create-release.yml` already documents the pitfall in its "Verify Cosign signature" step; the go-app orchestrator needed the same fix). Correct any already-published release bodies with `gh release edit --notes-file` — the tag is not affected.

**A successful `gh attestation verify` is silent when stdout is not a terminal — read the exit code, and prove the check can fail.** Run from a script or a tool call it prints nothing at all on success (measured with gh 2.83 on a GitHub-issued SLSA attestation), so "no output" is indistinguishable from "the command did nothing". Gate on `$?`, and confirm the instrument once against a tampered copy: appending a single byte changes the digest, the attestation lookup answers `HTTP 404: Not Found (…/attestations/sha256:…)` and the exit code is 1. Without that negative control a verification claim only says the command ran.

```bash
W=<org>/.github/.github/workflows/<signer>.yml   # omit --signer-workflow only when the repo's own workflow signed
gh attestation verify "$f" --repo "$R" --signer-workflow "$W"; echo "rc=$?"          # expect rc=0, no output
cp "$f" /tmp/t.tar.gz && printf x >> /tmp/t.tar.gz
gh attestation verify /tmp/t.tar.gz --repo "$R" --signer-workflow "$W"; echo "rc=$?" # expect 404, rc=1
```

**`gh attestation verify` takes exactly one artifact per call.** A glob such as `gh attestation verify dist/*.zip` expands to several arguments, and gh then stops with `too many arguments` and exit code 1 before it checks anything (measured with gh 2.102.0). Loop over the files, print each exit code, and let the last line fail when any file failed:

```bash
failed=0
for f in dist/*.zip; do
  gh attestation verify "$f" --repo "$R" --signer-workflow "$W"
  rc=$?
  printf '%s rc=%s\n' "$f" "$rc"
  [ "$rc" -eq 0 ] || failed=1
done
[ "$failed" -eq 0 ]   # status 1 when any artifact failed
```

## GitHub Artifact Attestations

GitHub's native attestation system using `actions/attest@v4`:

```yaml
- uses: actions/attest-build-provenance@v2
  with:
    subject-path: dist/*.tar.gz

- uses: actions/attest-sbom@v2
  with:
    subject-path: dist/*.tar.gz
    sbom-path: sbom.spdx.json
```

### Verification

```bash
gh attestation verify artifact.tar.gz --owner org-name
```

This checks the Sigstore transparency log for attestations matching the artifact digest and the expected source repository.

## SBOM Generation

Software Bill of Materials (SBOM) documents all components in a release.

### Formats

| Format | Standard | Tooling |
|--------|----------|---------|
| **SPDX** | ISO/IEC 5962:2021 | `anchore/sbom-action`, `syft` |
| **CycloneDX** | OWASP standard | `anchore/sbom-action`, `cdxgen` |

### Generation in CI

```yaml
- uses: anchore/sbom-action@v0
  with:
    format: spdx-json
    output-file: sbom.spdx.json
    artifact-name: sbom
```

### What SBOMs contain

- All direct and transitive dependencies with versions
- Package URLs (purls) for each component
- License information per component
- Relationship graph (dependency tree)

## Required Workflow Permissions

Release workflows need specific permissions for attestation and signing:

```yaml
permissions:
  contents: write        # Create releases, push tags
  id-token: write        # OIDC token for Sigstore keyless signing
  attestations: write    # GitHub artifact attestations
  packages: write        # Container registry (if applicable)
```

**Security note**: These permissions should only be granted to the release workflow, not to all workflows. Use `permissions` at the job level, not the workflow level, to minimize exposure.

## Signature Coverage: Follow the Chain, Do Not Count Files

A release with eight artifacts and one signature is not under-signed. Two
shapes are both correct, and they look very different in a file listing:

| Shape | What is signed | Listing |
|---|---|---|
| Per-asset | every artifact individually | `n` artifacts, `n` bundles |
| Manifest | the checksum file only | `n` artifacts, **1** bundle |

Under the manifest shape the signature covers `checksums.txt`, and
`checksums.txt` covers every artifact by hash — so verifying the signature and
then the checksums establishes the whole set. Signing each file as well would
be redundant.

**Counting `.sigstore.json` files is not an audit.** Reading a listing and
concluding "the SBOMs are unsigned" from one bundle beside three artifacts is a
false positive that costs real time — it invites you to "fix" a workflow that is
already correct. Establish coverage by running the chain:

```bash
cosign verify-blob --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp "<signing workflow>" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  checksums.txt
sha256sum -c checksums.txt     # every artifact must appear and match
```

What *is* worth checking: that the manifest lists **exactly** the shipped
artifacts. An artifact missing from `checksums.txt` is genuinely uncovered, and
that is invisible unless you compare the two sets rather than eyeball them.

### The signing identity is the reusable workflow

Keyless signing inside a called workflow carries **that workflow's**
`job_workflow_ref`, not the calling repository's. Verifying against the
consuming repo fails and looks like a broken signature:

```bash
# Wrong — never matches
--certificate-identity-regexp "^https://github\.com/(netresearch|lufox-digital)/my-app/"
# Right — the workflow that did the signing
--certificate-identity-regexp "^https://github\.com/(netresearch|lufox-digital)/\.github/\.github/workflows/release-go-app\.yml@"
```

Document the exact regexp in the repo's `SECURITY.md`, and **run it** when you
write it down: verification instructions rot silently, because nobody notices a
command nobody executes.

## Verification Commands Reference

| What to Verify | Command |
|----------------|---------|
| GitHub attestation | `gh attestation verify <artifact> --owner <org>` |
| Cosign blob signature | `cosign verify-blob --certificate-oidc-issuer <issuer> --certificate-identity-regexp <pattern> <artifact>` |
| Container signature | `cosign verify <image> --certificate-oidc-issuer <issuer> --certificate-identity-regexp <pattern>` |
| SBOM contents | `syft <artifact>` or `grype sbom:sbom.spdx.json` (for vulnerability scan) |
| SLSA provenance | `slsa-verifier verify-artifact <artifact> --source-uri github.com/org/repo` |

## Delegation

For detailed implementation of supply chain security measures, delegate to the `enterprise-readiness` skill which covers:

- Full SLSA compliance assessment and remediation
- Sigstore integration setup
- SBOM pipeline configuration
- OpenSSF Scorecard and Best Practices Badge
