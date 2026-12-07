**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | ไทย | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

<!--
  ======================================================================
   VD BACKUP  ::  root backup & restore, no grant prompt
   Full app/data backup & restore as root: KernelSU/APatch/Magisk WebUI.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Backup
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Backup.4807267/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](th-SECURITY) · [العربية](th-SECURITY) · [Čeština](th-SECURITY) · [Deutsch](th-SECURITY) · [Español](th-SECURITY) · [فارسی](th-SECURITY) · [Français](th-SECURITY) · [हिन्दी](th-SECURITY) · [Bahasa Indonesia](th-SECURITY) · [Italiano](th-SECURITY) · [日本語](th-SECURITY) · [한국어](th-SECURITY) · [Nederlands](th-SECURITY) · [Polski](th-SECURITY) · [Português](th-SECURITY) · [Русский](th-SECURITY) · [Svenska](th-SECURITY) · ไทย · [Türkçe](th-SECURITY) · [Українська](th-SECURITY) · [Tiếng Việt](th-SECURITY) · [中文](th-SECURITY)

---

# นโยบายความปลอดภัย

VDBackup ทำงานในฐานะ root และจัดการข้อมูลของคุณ รวมถึง (ถ้าเลือก) credential และ
วลีรหัสผ่าน (passphrase) สำหรับการเข้ารหัสของคุณ เราให้ความสำคัญกับความปลอดภัยอย่างจริงจัง

## การรายงานช่องโหว่

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/VD-Backup/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA thread:** https://xdaforums.com/t/VD-Backup.4807267/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

โปรดระบุคำอธิบายที่ชัดเจน และถ้าทำได้ ขั้นตอนการทำซ้ำปัญหา เราจะตอบกลับโดยเร็วที่สุด
เท่าที่จะทำได้ และให้เครดิตคุณหากคุณต้องการ

## หมายเหตุขอบเขต

- credential และ passphrase ถูกจัดเก็บแบบเข้ารหัสในขณะพัก (at rest) และไม่เคยถูกเขียน
  เป็นข้อความธรรมดา backup ไม่เคยผูกกับคีย์ฮาร์ดแวร์ที่ผูกกับอุปกรณ์ (เพื่อให้ยังคง
  พกพาได้) ซึ่งก็หมายความว่า passphrase คือสิ่งที่ปกป้อง backup ที่เข้ารหัส -
  จงเลือก passphrase ที่แข็งแรง
- ข้อมูลรับรองเหล่านี้อยู่ในที่จัดเก็บที่เข้ารหัสด้วยข้อมูลรับรอง (`/data/misc_ce`) ซึ่งล็อกจนกว่าจะปลดล็อกครั้งแรกหลังรีสตาร์ท จึงไม่สามารถอ่านได้ก่อนการปลดล็อกนั้นเลย ต่างจาก `/data/adb` การอัปเดตโมดูลจะย้ายสำเนาเก่าไปที่นั่นอย่างถาวร (ตรวจสอบแต่ละไฟล์ก่อนลบต้นฉบับ) และคงอยู่ข้ามการติดตั้งใหม่
- ปลายทางสำรองในเครื่องเองต้องยังคงเข้ารหัสขณะพัก อนุญาตเฉพาะที่จัดเก็บของผู้ใช้ภายในและแบบถอดได้เท่านั้น ไม่ใช่ `/data/adb`, `/data/system` หรือเส้นทางอื่นที่อ่านได้ก่อนปลดล็อกครั้งแรก และไม่ใช่การท่อง `..` สื่อ SD/USB แบบถอดได้ไม่ได้เข้ารหัสขณะพักเลย จึงมีการเตือน (ไม่บล็อก) ให้เปิดการเข้ารหัสข้อมูลสำรองสำหรับมัน
- แอปคู่หู Google Drive ซึ่งเป็นตัวเลือกเสริม ควรถูกซ่อนด้วย [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) เสมอ เพื่อไม่ให้
  มันเปิดเผยว่ามี root หรือ bootloader ที่ปลดล็อก
- การกู้คืนทำงานในฐานะ root ดังนั้นทุก archive จะถูกตรวจสอบก่อนที่จะมีการเขียนสิ่งใด: backup
  ที่เนื้อหาชี้ไปนอกเป้าหมายของมัน (path แบบสัมบูรณ์หรือองค์ประกอบ `..`) จะถูกปฏิเสธ และจะไม่มี
  ไฟล์ใดถูกแตกออกจนกว่าทั้ง archive จะผ่านการตรวจสอบ
- ทุก binary และ library ที่คอมไพล์มาล่วงหน้าสามารถตามรอยไปยัง upstream สาธารณะที่ตรึงไว้ซึ่งมี SHA-256
  ที่บันทึกไว้ และ manifest ถูกแนบมาบนอุปกรณ์ ดังนั้น payload ที่รวมมาจึงสามารถตรวจสอบและทำซ้ำได้
  ดู [BINARIES.md](th-BINARIES)

<!-- doc-footer -->

---

> _เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VD171 ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)_
