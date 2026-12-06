# นโยบายความปลอดภัย (Security Policy)

[English](SECURITY.md) | **ภาษาไทย**

## ขอบเขตและเวอร์ชันที่รองรับ

นโยบายนี้ครอบคลุมไฟล์ทะเบียน ช่องทางเผยแพร่ และไฟล์แพ็ก `.imugi.zip` ในคลัง `NiRUNELEM/imugi-lang-packs` (สาขา `main` และ GitHub Releases):

| ส่วนประกอบ | สถานะการรองรับ | รายละเอียด |
| :--- | :--- | :--- |
| `registry.json` | รองรับ (`main`) | ดัชนีทะเบียนหลัก (`imugi-registry-v1`) สำหรับ Imugi Hub `v1.x` (`v1.1.2+`) |
| `<game_key>/<server>/<channel>/*.channel.json` | รองรับ (`main`) | ข้อมูลเวอร์ชันพร้อมค่า `bundle_sha256` และ `master_sha256` |
| `*.imugi.zip` และ `SHA256SUMS.txt` | รองรับ (GitHub Releases) | แพ็กภาษา Pure-Unicode v2 ตารางสำรอง และฟอนต์ SIL OFL 1.1 |

รีโพนี้เผยแพร่เฉพาะข้อความแปล metadata และฟอนต์โอเพนซอร์สเท่านั้น ไม่มีการแจกไฟล์รันเกม ไฟล์เกมต้นฉบับ คีย์ถอดรหัส หรือ DLL hook

## มาตรการความปลอดภัยที่ตรวจสอบและใช้งานจริง

ช่องทางแพ็กภาษาและไฟล์ `.imugi.zip` มีการตรวจสอบความปลอดภัยหลายชั้นทั้งฝั่งจัดทำแพ็กและฝั่ง Imugi Hub:

- **บังคับตรวจสอบ SHA-256 ทุกแพ็ก:** ไฟล์ channel ระบุ `bundle_sha256` และ `master_sha256` แบบ 64-hex (`validate_sha256_hex`) โดย Imugi Hub จะปฏิเสธแพ็กที่ไม่มีแฮช ตรวจสอบไฟล์ `.imugi.zip` ก่อนแตกไฟล์ และตรวจแฮชรายไฟล์ตาม `pack/pack_manifest.json` (`verify_pack_manifest`)
- **ป้องกัน Zip Slip, Zip Bomb และจำกัดนามสกุลไฟล์:** ก่อนแตกไฟล์ `safe_unzip_allowlisted` จะตรวจรายการทั้งหมดในซิปก่อนเขียนลงดิสก์:
  - ปฏิเสธพาธที่มี `..`, `:`, หรือขึ้นต้นด้วย `/` หรือ `\` รวมถึง symlink และ junction (`reject_symlink_or_reparse_in_tree`)
  - จำกัดขนาดดาวน์โหลดแพ็กไว้ที่ `150 MB` (`MAX_REMOTE_BUNDLE_BYTES`) จำกัดจำนวนไฟล์ในแพ็กไม่เกิน `2,000` ไฟล์ และขนาดหลังแตกไม่เกิน `1 GiB` (`1073741824` ไบต์)
  - อนุญาตเฉพาะนามสกุลไฟล์ข้อมูล/ฟอนต์/ภาพที่กำหนด (บล็อก `.exe`, `.dll`, `.ps1`, `.bat` และไฟล์สคริปต์/ไบนารีทั้งหมด)
- **HTTPS-Only และ Origin Isolation:** แหล่งทะเบียน, channel และ URL ของแพ็กต้องเป็น `https://` เท่านั้น (บล็อก `http://`) ห้ามเปลี่ยนเส้นทางจาก `https://` ไป `file://` และผ่านการตรวจ anti-SSRF ทุก redirect hop (สูงสุด 5 hops, TLS 1.2+)
- **แยก Pure-Unicode Master ออกจาก Build-Time Shaper:** ไฟล์ `translation_master.json` ที่แจกจ่ายเป็น Pure Unicode 100% ปราศจากอักขระ PUA (`U+F700..U+F71A`) และ `U+200B` โดยการจัดรูปสระ/วรรณยุกต์ การตัดคำ `U+200B` และการแปลง PUA แบบคงความยาวไบต์ (`FixedSlot` สำหรับ `static_ui`) จะทำงานตอน build/patch เท่านั้น
- **ตรวจคุณภาพ UTF-8, แท็ก และความกว้างพิกเซล:** ก่อนปล่อยแพ็กมีการตรวจอัตโนมัติครบถ้วน ทั้งความครบถ้วนของตัวแปร `{...}` (`broken_braces`), แท็ก `<actionkey>`, การปลอด `U+200B` ใน `static_ui`, การตัดแท็ก RichText ว่าง, การตรวจตัวอักษร CJK ตกค้าง และการวัดความกว้างพิกเซลจริงจากไฟล์ฟอนต์ TTF (`audit_pixel_budget`)
- **ผูกสิทธิ์ตามเกมและตรวจความเข้ากันได้:** โครงสร้าง `imugi-mod-pack-v2` ผูกกับเกม เซิร์ฟเวอร์ และชื่อ `.exe` เป้าหมายอย่างเคร่งครัด (`validate_strict_binding`, `matches_game`) พร้อมรองรับเกต `min_hub_version` และ `required_features` (`v2_manifest`, `override_dir`, `addon_v1`, `thai_shaper_v2`) ผ่าน `check_hub_compatibility`

## ขอบเขตที่ไม่ครอบคลุมและความไว้วางใจของแหล่งข้อมูล

- **รูปแบบการยืนยันตัวตนของ Channel:** แพ็กภาษาใช้การส่งผ่าน GitHub HTTPS ร่วมกับค่าตรวจ SHA-256 (`bundle_sha256` / `master_sha256` / `pack_manifest.json`) ไม่ได้ใช้ลายเซ็น Ed25519 แยกไฟล์ (ซึ่งใช้กับไบนารีของ `imugi-hub` และ `imugi-addons`) หากผู้ใช้เพิ่ม URL `registry.json` หรือ `channel.json` จากบุคคลภายนอก ผู้ใช้ต้องพิจารณาความน่าเชื่อถือของผู้ดูแลแหล่งนั้นด้วยตนเอง
- **ไม่รันโค้ดและปกป้องไฟล์เกมต้นฉบับ:** แพ็กภาษาไม่มีโค้ดปฏิบัติการ ไม่ใช้ DLL injection ไม่แก้ไข Windows Registry และไม่แก้ไขโฟลเดอร์เกมจริงระหว่างขั้นตอนดึงข้อความหรือ QA รวมถึงสำรองไฟล์เกมต้นฉบับแบบ content-addressed SHA-256 (`backup/blobs/<sha256>`) ก่อนเขียนไฟล์ทุกครั้ง

## การแจ้งช่องโหว่ด้านความปลอดภัย

หากพบช่องโหว่หรือปัญหาด้านความปลอดภัยใน `registry.json`, `.channel.json`, โครงสร้าง `.imugi.zip` หรือระบบตรวจสอบแพ็ก:

- **แจ้งช่องโหว่แบบส่วนตัว (แนะนำ):** เปิดรายงานผ่าน GitHub Security Advisory ที่ [https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new](https://github.com/NiRUNELEM/imugi-lang-packs/security/advisories/new)
- **บั๊กคำแปลหรือข้อมูล channel ทั่วไป:** เปิด Issue ได้ที่ [https://github.com/NiRUNELEM/imugi-lang-packs/issues](https://github.com/NiRUNELEM/imugi-lang-packs/issues)

โปรดระบุ Pack ID, ช่องทางหรือแท็ก Release และขั้นตอนการทำซ้ำ ห้ามอัปโหลดไฟล์ตัวเกม ไฟล์เกมต้นฉบับ คีย์ถอดรหัส หรือ `.release-keys/`
