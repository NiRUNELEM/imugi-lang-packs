# Security Policy

**English** | [ภาษาไทย](SECURITY.th.md)

## Supported Scope

| Component | Supported | Notes |
| :--- | :--- | :--- |
| `registry.json` | Yes (`main`) | Language pack registry index |
| `*.channel.json` | Yes (`main`) | Channel manifests with `bundle_sha256` and `master_sha256` |
| `*.imugi.zip` & `SHA256SUMS.txt` | Yes (Releases) | Pure-Unicode language packs and open-licensed fonts |

## Security Model

- **Mandatory SHA-256 Digests:** Channels declare `bundle_sha256` and `master_sha256`, and Imugi Hub verifies every packaged file in `pack/pack_manifest.json` before applying.
- **Archive & Extension Guards:** Rejects Zip Slip traversal, symlinks/reparse points, Zip Bomb limits, and executable or script extensions.
- **HTTPS & Compatibility Gating:** Enforces HTTPS (TLS 1.2+) with anti-SSRF origin checks and strict game/build binding.
- **Pure-Unicode QA:** Keeps master dictionaries pure Unicode and verifies tags, placeholders, and font widths before release.

## Trust Boundaries

- Feeds rely on HTTPS and SHA-256 digests without detached Ed25519 signatures; only subscribe to feeds from maintainers you trust.
- Packs contain zero executables, perform zero DLL injection, and make zero Registry changes.

## Reporting a Vulnerability

- **Private Report (Preferred):** [Open a Security Advisory](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new)
- **Non-Sensitive Bugs:** [Open a GitHub Issue](https://github.com/NiRUNELEM/imugi-lang-packs/issues)

Never upload game files, decryption keys, or `.release-keys/`.
