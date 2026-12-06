# Imugi Language Packs

**English** | [ภาษาไทย](README.th.md)

Language pack registry and channels for [Imugi Hub](https://github.com/NiRUNELEM/imugi-hub).

## Published Channels

| Game | Server | Pack ID | Version | Target Build | Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Azur Promilia | JP | `azur-promilia-jp-th-gt-translate` | `2026.12.04` | `3330236` | [v2026.12.04](https://github.com/NiRUNELEM/imugi-lang-packs/releases/tag/azur-promilia-jp-th-gt-translate-v2026.12.04) |

Channels are indexed in [`registry.json`](registry.json) for versioned updates and SHA-256 verification.

## Layout

Git stores lightweight metadata only (`registry.json` and `<game_key>/`). Packaged `.imugi.zip` files are hosted on [GitHub Releases](https://github.com/NiRUNELEM/imugi-lang-packs/releases).

```text
imugi-lang-packs/
├── README.md
├── README.th.md
├── SECURITY.md
├── SECURITY.th.md
├── registry.json
└── <game_key>/
    └── <server>/
        └── <channel>/
            └── <version>-b<build>.channel.json
```

## Usage

Pre-configured in the Azur Promilia instance recipes (`JP`, `TW`). Manual source URL (**Language Packs > Source**):

```text
https://raw.githubusercontent.com/NiRUNELEM/imugi-lang-packs/main/registry.json
```

## Repositories

- **App:** [NiRUNELEM/imugi-hub](https://github.com/NiRUNELEM/imugi-hub) ([Releases](https://github.com/NiRUNELEM/imugi-hub/releases/latest))
- **Instances:** [NiRUNELEM/imugi-instances](https://github.com/NiRUNELEM/imugi-instances)
- **Language Packs:** [NiRUNELEM/imugi-lang-packs](https://github.com/NiRUNELEM/imugi-lang-packs)
- **Add-ons:** [NiRUNELEM/imugi-addons](https://github.com/NiRUNELEM/imugi-addons)

## Security

See [SECURITY.md](SECURITY.md) ([นโยบายความปลอดภัยภาษาไทย](SECURITY.th.md)) for supported versions, SHA-256 and archive guards, trust boundaries, and vulnerability reporting.

## License & Disclaimer

Registry and channel metadata are licensed under the [MIT License](LICENSE). Language pack contents are provided for personal use with legally owned copies of the target games (see [LICENSE](LICENSE)); bundled **Noto Sans Thai Looped** fonts are licensed under the **SIL Open Font License 1.1** (see [FONT-LICENSES.txt](FONT-LICENSES.txt)). No game executables, game archives, decryption keys, or DLL hooks are distributed. All game titles and trademarks belong to their respective owners.
