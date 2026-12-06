# Imugi Language Packs

[English](README.md) | **ภาษาไทย**

คลังทะเบียนและช่องทางดาวน์โหลดแพ็กภาษาสำหรับ [Imugi Hub](https://github.com/NiRUNELEM/imugi-hub)

## ช่องทางแพ็กภาษาที่เผยแพร่

| เกม | เซิร์ฟเวอร์ | Pack ID | เวอร์ชัน | บิลด์เป้าหมาย | Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Azur Promilia | JP | `azur-promilia-jp-th-gt-translate` | `2026.12.04` | `3330236` | [v2026.12.04](https://github.com/NiRUNELEM/imugi-lang-packs/releases/tag/azur-promilia-jp-th-gt-translate-v2026.12.04) |

รายการทั้งหมดถูกรวมไว้ใน [`registry.json`](registry.json) สำหรับตรวจอัปเดตตามเวอร์ชันและตรวจสอบ SHA-256

## โครงสร้างไฟล์

ใน Git เก็บเฉพาะไฟล์ metadata ขนาดเล็ก (`registry.json` และ `<game_key>/`) ส่วนไฟล์แพ็ก `.imugi.zip` โฮสต์อยู่บน [GitHub Releases](https://github.com/NiRUNELEM/imugi-lang-packs/releases)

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

## การใช้งาน

ตั้งค่าเริ่มต้นไว้ใน Instance ของ Azur Promilia (`JP`, `TW`) แล้ว หรือเพิ่ม URL เองได้ที่ **แพ็กภาษา > แหล่งแพ็ก (Language Packs > Source)**:

```text
https://raw.githubusercontent.com/NiRUNELEM/imugi-lang-packs/main/registry.json
```

## Repositories

- **App:** [NiRUNELEM/imugi-hub](https://github.com/NiRUNELEM/imugi-hub) ([Releases](https://github.com/NiRUNELEM/imugi-hub/releases/latest))
- **Instances:** [NiRUNELEM/imugi-instances](https://github.com/NiRUNELEM/imugi-instances)
- **Language Packs:** [NiRUNELEM/imugi-lang-packs](https://github.com/NiRUNELEM/imugi-lang-packs)
- **Add-ons:** [NiRUNELEM/imugi-addons](https://github.com/NiRUNELEM/imugi-addons)

## ความปลอดภัย

ดูรายละเอียดเวอร์ชันที่รองรับ การตรวจสอบ SHA-256 และซิปแพ็ก ขอบเขตความไว้วางใจ และช่องทางแจ้งช่องโหว่ได้ที่ [SECURITY.th.md](SECURITY.th.md) ([English Security Policy](SECURITY.md))

## ใบอนุญาตและข้อสงวนสิทธิ์

ไฟล์ metadata (`registry.json` และ `.channel.json`) อยู่ภายใต้ [MIT License](LICENSE) เนื้อหาแพ็กภาษาแจกเพื่อการใช้งานส่วนตัวร่วมกับตัวเกมแท้ของผู้ใช้ (รายละเอียดใน [LICENSE](LICENSE)) ส่วนฟอนต์ **Noto Sans Thai Looped** ที่แนบมาอยู่ภายใต้ **SIL Open Font License 1.1** ([FONT-LICENSES.txt](FONT-LICENSES.txt)) รีโพนี้ไม่แจกไฟล์รันเกม ไฟล์เกมต้นฉบับ คีย์ถอดรหัส หรือ DLL ฉีดโค้ด ชื่อเกมและเครื่องหมายการค้าเป็นลิขสิทธิ์ของเจ้าของสิทธิ์นั้นๆ
