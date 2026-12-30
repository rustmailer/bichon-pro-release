# Bichon Pro / Enterprise / Desktop releases

This repository hosts the release binaries for **Bichon Pro**, **Bichon Enterprise** and **Bichon Desktop**.
The source code is private; only build artifacts and checksums are published here.

## Downloads

Every release attaches:

- `bichon-pro-<version>-<platform>.tar.gz` / `.zip` — includes `bichon-pro`, `bichon-admin` and `bichon-cli`
- `bichon-enterprise-<version>-<platform>.tar.gz` / `.zip` — includes `bichon-enterprise`, `bichon-admin` and `bichon-cli`
- `bichon-tools-<version>-<platform>.tar.gz` — the Linux admin/CLI tools used by the Docker images
- `BichonDesktop-<version>-x86_64-apple-darwin.dmg` / `BichonDesktop-<version>-aarch64-apple-darwin.dmg` — Bichon Desktop for macOS
- `BichonDesktop-<version>-x64.msi` — Bichon Desktop for Windows x64
- `sbom-bichon-desktop-<version>.cdx.json` — CycloneDX SBOM for Bichon Desktop
- `SHA256SUMS.txt` — SHA-256 checksums of every published archive
- `SHA256SUMS.txt.sigstore.json` — keyless [cosign](https://github.com/sigstore/cosign)
  signature bundle for `SHA256SUMS.txt`, tied to the GitHub Actions release
  workflow identity

Each archive also bundles its own `sbom.cdx.json` (CycloneDX SBOM, generated
once per edition and identical across platforms) and
`security-report/security-verification-<version>.{html,json}` (per-release
Security Verification Report, developer self-assessment).

Platforms: Linux x86_64 (glibc and musl), Linux aarch64, macOS x86_64 / aarch64 and
Windows x86_64. Bichon Desktop is published for macOS x86_64 / aarch64 and
Windows x86_64 only (the Docker images contain only the server editions).

Verify the download before running it:

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Verify the keyless signature bundle on SHA256SUMS.txt
cosign verify-blob SHA256SUMS.txt \
  --bundle SHA256SUMS.txt.sigstore.json \
  --certificate-identity-regexp '^https://github.com/rustmailer/bichon-pro-release/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Build provenance attestations (SLSA) are published via GitHub's attestation API
for each archive and for `SHA256SUMS.txt`:

```bash
gh attestation verify bichon-pro-<version>-x86_64-unknown-linux-gnu.tar.gz \
  --repo rustmailer/bichon-pro-release
```

The Docker images are built with Buildx provenance and SBOM attestations; pin
them by digest (`rustmailer/bichon-pro@sha256:...`) in production. These are
developer-maintained artifacts and self-assessments — not a third-party audit.

```powershell
# Windows (compare with the matching line in SHA256SUMS.txt)
Get-FileHash .\bichon-pro-<version>-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

Both binaries are built from the same source and differ only in the edition a fresh
trial unlocks: `bichon-pro` starts a Pro trial, `bichon-enterprise` starts an Enterprise
trial. A license always overrides the trial edition.

## Documentation

- Documentation: <https://bichon.rustmailer.com/docs>
- Editions and feature comparison: <https://bichon.rustmailer.com/docs/editions>
- Licensing: <https://bichon.rustmailer.com/docs/licensing>

The Pro and Enterprise feature pages are grouped in the same documentation sidebar,
starting from the Editions page.

## Issues

This repository is for downloads only and does not track issues.

Please report bugs and feature requests in the community repository:
<https://github.com/rustmailer/bichon/issues>

Do not paste license keys, machine IDs, customer mailboxes or other private data into a
public issue. For security reports, email <rustmailer.git@gmail.com> instead of opening a
public issue.

## License

Bichon Pro and Bichon Enterprise are commercial editions. See the licensing
documentation for trial, license and update terms.
