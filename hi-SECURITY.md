**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | हिन्दी | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# सुरक्षा नीति

VDBackup root के रूप में चलता है और आपके data और (वैकल्पिक रूप से) आपके credentials और
encryption passphrases को संभालता है। हम सुरक्षा को गंभीरता से लेते हैं।

## किसी भेद्यता की रिपोर्ट करना

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/VD-Backup/issues (केवल non-security reports)
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA thread:** https://xdaforums.com/t/VD-Backup.4807267/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Telegram:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

एक स्पष्ट विवरण शामिल करें और, यदि संभव हो, तो पुन: उत्पन्न करने के चरण। हम जितनी जल्दी
हो सके जवाब देंगे और अगर आप चाहें तो आपको श्रेय देंगे।

## Scope नोट्स

- Credentials और passphrases rest पर encrypted संग्रहीत होते हैं और कभी clear text में नहीं
  लिखे जाते। Backups कभी device-bound hardware keys से बंधे नहीं होते (ताकि वे portable
  रहें), जिसका यह भी मतलब है कि passphrase ही है जो एक encrypted backup की रक्षा करता है -
  एक मजबूत चुनें।
- वैकल्पिक Google Drive companion app को हमेशा HMA-OSS के साथ छिपाया जाना चाहिए ताकि
  यह root या एक unlocked bootloader को प्रकट न करे।
