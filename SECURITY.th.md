# นโยบายความปลอดภัย (Security Policy)

[English](SECURITY.md) | **ภาษาไทย**

## ขอบเขตที่รองรับ

| ส่วนประกอบ | สถานะ | หมายเหตุ |
| :--- | :--- | :--- |
| `registry.json` | รองรับ (`main`) | ดัชนีแพ็กภาษา (`imugi-registry-v1`) สำหรับ Imugi Hub `v1.1.2+` |
| `<game_key>/<server>/<channel>/*.channel.json` | รองรับ (`main`) | ไฟล์เวอร์ชันพร้อม `bundle_sha256` และ `master_sha256` |
| `*.imugi.zip` และ `SHA256SUMS.txt` | รองรับ (Releases) | แพ็กภาษาแบบ Pure Unicode และฟอนต์โอเพนซอร์ส |

รีโปนี้แจกเฉพาะข้อความคำแปล ข้อมูลเมตา และฟอนต์เท่านั้น ไม่มีไฟล์รันโปรแกรมหรือ DLL

## กลไกความปลอดภัยหลัก

- **บังคับตรวจ SHA-256:** ช่องทางออนไลน์ระบุ `bundle_sha256` และ `master_sha256` Imugi Hub ปฏิเสธแพ็กที่ไม่มีแฮชถูกต้อง และตรวจความสมบูรณ์ทุกไฟล์ใน `pack/pack_manifest.json` ก่อนใช้งาน
- **ป้องกันไฟล์ซิปและนามสกุลไฟล์:** ตรวจ `..` symlink/junction และขีดจำกัด Zip Bomb ก่อนแตกไฟล์ พร้อมอนุญาตเฉพาะไฟล์ข้อมูลและภาพ/ฟอนต์ (บล็อก `.exe`, `.dll` และสคริปต์)
- **HTTPS-Only และเกตความเข้ากันได้:** ใช้ HTTPS (TLS 1.2+) พร้อมกัน SSRF ตรวจการผูกกับตัวเกม และรองรับ `min_hub_version` / `required_features`
- **Pure Unicode และตรวจ QA:** คงคำแปลหลักเป็น Pure Unicode ไม่ปน PUA/U+200B และผ่านการตรวจตัวแปร แท็ก และความกว้างฟอนต์ก่อนเผยแพร่

## ขอบเขตและความไว้วางใจ

- แหล่งแพ็กภาษาอาศัย HTTPS ร่วมกับค่าตรวจ SHA-256 (ไม่ได้ใช้ลายเซ็นแยก Ed25519) ควรเพิ่มลิงก์แหล่งภายนอกจากผู้ดูแลที่ไว้ใจได้เท่านั้น
- แพ็กภาษาไม่มีโค้ดทำงาน ไม่ฉีด DLL และไม่แก้ Windows Registry

## การแจ้งช่องโหว่

- **แจ้งแบบส่วนตัว (แนะนำ):** [เปิด GitHub Security Advisory](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new)
- **บั๊กทั่วไป:** [เปิด GitHub Issue](https://github.com/NiRUNELEM/imugi-lang-packs/issues)

ห้ามอัปโหลดไฟล์เกม คีย์ถอดรหัส หรือ `.release-keys/`
