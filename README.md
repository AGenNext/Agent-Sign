# agent-sign

Vendor-neutral signing helper for OCI artifacts, agent runtimes, and WebAssembly/AI infrastructure supply chains.

`agent-sign` standardizes Sigstore Cosign commands for agent projects without making every product repo own its own signing wrapper.

## Repository Metadata

Suggested GitHub description:

```text
Vendor-neutral Sigstore/Cosign helper for signing and verifying OCI artifacts, agent runtimes, and WASM supply-chain releases.
```

Suggested topics:

```text
sigstore
cosign
oci
oci-artifacts
supply-chain
provenance
sbom
wasm
agents
cncf
security
github-actions
```

License:

```text
Apache-2.0
```

## Purpose

It standardizes Sigstore Cosign commands for:

- keyless signing with OIDC
- signature verification
- local/manual signing
- GitHub Actions integration

The tool does not replace Cosign. It wraps Cosign with project conventions that can be reused across agent repositories.

## Requirements

- Cosign
- An OCI image or artifact reference
- For keyless signing: an OIDC-capable environment such as GitHub Actions

## Usage

Verify an image:

```bash
./bin/agent-sign verify ghcr.io/agennext/agent-search:latest \
  --identity 'https://github.com/AGenNext/Agent-Search/.github/workflows/oci-publish.yml@refs/heads/main'
```

Sign an image:

```bash
./bin/agent-sign sign ghcr.io/agennext/agent-search:latest
```

## GitHub Actions

Minimal permissions:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
```

Install Cosign:

```yaml
- uses: sigstore/cosign-installer@v3
```

Sign digest:

```bash
./bin/agent-sign sign ghcr.io/agennext/agent-search@sha256:...
```

## Boundary

`agent-sign` is a signing tool repo. Product repos should keep their own build/publish workflows and call this tool or mirror its commands.
