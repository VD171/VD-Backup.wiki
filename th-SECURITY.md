**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | ไทย | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# นโยบายความปลอดภัย

VDBackup ทำงานในฐานะ root และจัดการข้อมูลของคุณ รวมถึง (ถ้าเลือก) credential และ
วลีรหัสผ่าน (passphrase) สำหรับการเข้ารหัสของคุณ เราให้ความสำคัญกับความปลอดภัยอย่างจริงจัง

## การรายงานช่องโหว่

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/VD-Backup/issues (เฉพาะรายงานที่ไม่เกี่ยวกับความปลอดภัยเท่านั้น)
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA thread:** https://xdaforums.com/t/VD-Backup.4807267/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Telegram:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

โปรดระบุคำอธิบายที่ชัดเจน และถ้าทำได้ ขั้นตอนการทำซ้ำปัญหา เราจะตอบกลับโดยเร็วที่สุด
เท่าที่จะทำได้ และให้เครดิตคุณหากคุณต้องการ

## หมายเหตุขอบเขต

- credential และ passphrase ถูกจัดเก็บแบบเข้ารหัสในขณะพัก (at rest) และไม่เคยถูกเขียน
  เป็นข้อความธรรมดา backup ไม่เคยผูกกับคีย์ฮาร์ดแวร์ที่ผูกกับอุปกรณ์ (เพื่อให้ยังคง
  พกพาได้) ซึ่งก็หมายความว่า passphrase คือสิ่งที่ปกป้อง backup ที่เข้ารหัส -
  จงเลือก passphrase ที่แข็งแรง
- แอปคู่หู Google Drive ซึ่งเป็นตัวเลือกเสริม ควรถูกซ่อนด้วย HMA-OSS เสมอ เพื่อไม่ให้
  มันเปิดเผยว่ามี root หรือ bootloader ที่ปลดล็อก
