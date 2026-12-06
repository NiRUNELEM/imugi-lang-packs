# Security Policy

**English** | [ภาษาไทย](SECURITY.th.md)

## Supported Versions & Scope

This policy covers the registry, channel manifests, and packaged `.imugi.zip` releases in `NiRUNELEM/imugi-lang-packs` (`main` branch and GitHub Releases):

| Component | Supported | Notes |
| :--- | :--- | :--- |
| `registry.json` | Yes (`main`) | Registry index (`imugi-registry-v1`) for Imugi Hub `v1.x` (`v1.1.2+`) |
| `<game_key>/<server>/<channel>/*.channel.json` | Yes (`main`) | Versioned release descriptors with `bundle_sha256` and `master_sha256` |
| `*.imugi.zip` & `SHA256SUMS.txt` | Yes (GitHub Releases) | Pure-Unicode v2 language packs, fallback tables, and SIL OFL 1.1 fonts |

This repository distributes localization text, metadata, and open-licensed fonts only. It never ships game executables, game archives, decryption keys, or DLL hooks.

## Verified Security Controls

Language pack channels and `.imugi.zip` archives are protected by layered verification across packaging and client-side installation:

- **Mandatory SHA-256 Verification:** Channel manifests declare 64-hex `bundle_sha256` and `master_sha256` digests (`validate_sha256_hex`). Imugi Hub rejects remote bundles without a valid SHA-256 checksum, verifies downloaded `.imugi.zip` bytes before extraction, and verifies per-file hashes in `pack/pack_manifest.json` (`verify_pack_manifest`).
- **Zip Slip, Zip Bomb & Extension Allowlist Guards:** Pre-extract validation (`safe_unzip_allowlisted`) inspects every archive entry before writing to disk:
  - Rejects `..`, `:`, and leading `/` or `\` path traversal entries, plus symlinks and junctions (`reject_symlink_or_reparse_in_tree`).
  - Caps remote bundle downloads at `150 MB` (`MAX_REMOTE_BUNDLE_BYTES`), pack archives at `2,000` entries and `1 GiB` uncompressed stream size (`1073741824` bytes).
  - Enforces a strict data/asset extension allowlist (blocking `.exe`, `.dll`, `.ps1`, `.bat`, and all script/binary types).
- **HTTPS-Only & Origin Isolation:** Remote registries, channels, and bundle URLs must use `https://` (`http://` is blocked), cannot pivot from `https://` to `file://`, and pass anti-SSRF IP/DNS/redirect validation (max 5 hops, TLS 1.2+).
- **Pure-Unicode Master vs Build-Time Shaper:** Distributed `translation_master.json` files remain 100% pure Unicode without PUA codepoints (`U+F700..U+F71A`) or build-time `U+200B` pollution. Normalization, word-wrap segmentation, and byte-preserving `FixedSlot` (`static_ui`) PUA shaping execute deterministically at build/patch time.
- **UTF-8, Tag & Pixel-Width QA Audit:** Releases undergo automated validation covering UTF-8 integrity, placeholder brace parity (`broken_braces`), atomic `<actionkey>` preservation, `static_ui` zero-`U+200B` fixed-slot compliance, empty RichText tag removal, residual CJK detection, and TTF glyph/pixel-budget measurement (`audit_pixel_budget`).
- **Binding & Compatibility Gating:** `imugi-mod-pack-v2` manifests bind strictly to target game/server/executable identifiers (`validate_strict_binding`, `matches_game`) and support `min_hub_version` / `required_features` (`v2_manifest`, `override_dir`, `addon_v1`, `thai_shaper_v2`) compatibility checks via `check_hub_compatibility`.

## Non-Goals & User Trust Boundaries

- **Channel Verification Design:** Language pack channels rely on GitHub HTTPS transport and SHA-256 checksums (`bundle_sha256` / `master_sha256` / `pack_manifest.json`) rather than detached Ed25519 signatures (which are used for `imugi-hub` and `imugi-addons` executables). Users adding third-party `registry.json` or `channel.json` URLs must trust those source maintainers.
- **Zero Code Execution & Read-Only Live Protection:** Language packs contain zero executable code, perform zero DLL injection, and make zero Windows Registry writes. Live game folders are treated as read-only during extraction/QA and are backed up with SHA-256 deduplicated blobs (`backup/blobs/<sha256>`) before any user-initiated commit.

## Reporting a Vulnerability

If you discover a security issue in `registry.json`, `.channel.json` manifests, `.imugi.zip` packaging, or pack validation:

- **Private Security Report (Preferred):** Open a GitHub Security Advisory at [https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new).
- **Non-Sensitive Translation / Channel Bugs:** Open a standard issue at [https://github.com/NiRUNELEM/imugi-lang-packs/issues](https://github.com/NiRUNELEM/imugi-lang-packs/issues).

Please include the affected pack ID, channel or release tag, and reproduction steps. Never upload game binaries, game archives, decryption keys, or `.release-keys/`.
