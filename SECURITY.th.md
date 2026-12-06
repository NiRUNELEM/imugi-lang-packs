# นโยบายความปลอดภัย (Security Policy)

[English](SECURITY.md) | **ภาษาไทย**

## ขอบเขตที่รองรับ

| ส่วนประกอบ | สถานะ | หมายเหตุ |
| :--- | :--- | :--- |
| `registry.json` | รองรับ (`main`) | ดัชนีแหล่งแพ็กภาษาหลัก |
| `*.channel.json` | รองรับ (`main`) | ไฟล์ช่องทางพร้อม `bundle_sha256` และ `master_sha256` |
| `*.imugi.zip` และ `SHA256SUMS.txt` | รองรับ (Releases) | แพ็กภาษาแบบ Pure Unicode และฟอนต์โอเพนซอร์ส |

## กลไกความปลอดภัยหลัก

- **บังคับตรวจ SHA-256:** ช่องทางระบุ `bundle_sha256` และ `master_sha256` และ Imugi Hub ตรวจทุกไฟล์ใน `pack/pack_manifest.json` ก่อนใช้งาน
- **ป้องกันไฟล์ซิปและนามสกุล:** ปฏิเสธ Zip Slip symlink/reparse point ขีดจำกัด Zip Bomb และไฟล์รันโปรแกรมหรือสคริปต์
- **HTTPS และผูกเวอร์ชันเกม:** บังคับใช้ HTTPS (TLS 1.2+) พร้อมกัน SSRF และตรวจการผูกกับเกมและบิลด์อย่างเข้มงวด
- **ตรวจคุณภาพ Pure Unicode:** คงพจนานุกรมหลักเป็น Pure Unicode และตรวจแท็ก ตัวแปร รวมถึงความกว้างฟอนต์ก่อนเผยแพร่

## ขอบเขตและความไว้วางใจ

- แหล่งแพ็กภาษาอาศัย HTTPS และค่า SHA-256 โดยไม่มีลายเซ็นแยก Ed25519 ควรสมัครรับแหล่งจากผู้ดูแลที่ไว้ใจได้เท่านั้น
- แพ็กภาษาไม่มีไฟล์รันโปรแกรม ไม่ฉีด DLL และไม่แก้ Windows Registry

## การแจ้งช่องโหว่

- **แจ้งแบบส่วนตัว (แนะนำ):** [เปิด GitHub Security Advisory](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new)
- **บั๊กทั่วไป:** [เปิด GitHub Issue](https://github.com/NiRUNELEM/imugi-lang-packs/issues)

ห้ามอัปโหลดไฟล์เกม คีย์ถอดรหัส หรือ `.release-keys/`
