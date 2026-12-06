# Security Policy

**English** | [ภาษาไทย](SECURITY.th.md)

## Supported Scope

| Component | Supported | Notes |
| :--- | :--- | :--- |
| `registry.json` | Yes (`main`) | Registry index (`imugi-registry-v1`) for Imugi Hub `v1.2.0+` |
| `<game_key>/<server>/<channel>/*.channel.json` | Yes (`main`) | Versioned feed manifests with `bundle_sha256` and `master_sha256` |
| `*.imugi.zip` & `SHA256SUMS.txt` | Yes (Releases) | Pure-Unicode language packs and open-licensed fonts |

This repository distributes localization text, metadata, and fonts only — zero executables or DLL hooks.

## Security Model

- **Mandatory SHA-256 Digests:** Remote channels declare `bundle_sha256` and `master_sha256`; Imugi Hub rejects bundles without valid hashes and verifies all packaged files in `pack/pack_manifest.json` before applying.
- **Archive & Extension Guards:** `.imugi.zip` extraction rejects traversal/symlinks/reparse points, enforces Zip Bomb entry/byte caps, and restricts files to a data/asset allowlist (blocking `.exe`, `.dll`, and scripts).
- **HTTPS-Only & Compatibility Gating:** Feeds enforce HTTPS (TLS 1.2+) with anti-SSRF/origin isolation, strict game/build binding, and optional `min_hub_version` / `required_features` checks.
- **Pure-Unicode & QA Audit:** Master dictionaries stay pure Unicode without PUA/U+200B pollution and pass placeholder, tag, and font-width checks before release.

## Trust Boundaries

- Language pack feeds rely on GitHub HTTPS transport and SHA-256 checksums rather than detached Ed25519 signatures; only subscribe to third-party feeds from maintainers you trust.
- Packs contain zero executable code, perform zero DLL injection, and make zero Registry edits.

## Reporting a Vulnerability

- **Private Report (Preferred):** [Open a Security Advisory](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new)
- **Non-Sensitive Bugs:** [Open a GitHub Issue](https://github.com/NiRUNELEM/imugi-lang-packs/issues)

Never upload game binaries, archives, decryption keys, or `.release-keys/`.
