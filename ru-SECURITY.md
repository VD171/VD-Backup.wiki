**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | Русский | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Политика безопасности

VDBackup работает от имени root и обрабатывает ваши данные и (опционально) ваши учётные данные и
парольные фразы шифрования. Мы относимся к безопасности серьёзно.

## Сообщение об уязвимости

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/VD-Backup/issues (только несвязанные с безопасностью сообщения)
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA thread:** https://xdaforums.com/t/VD-Backup.4807267/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Telegram:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Приложите ясное описание и, если возможно, шаги для воспроизведения. Мы ответим как
можно скорее и укажем ваше авторство, если вы того пожелаете.

## Замечания по области действия

- Учётные данные и парольные фразы хранятся зашифрованными в состоянии покоя и никогда не записываются в
  открытом виде. Резервные копии никогда не привязываются к аппаратным ключам устройства (чтобы они оставались
  переносимыми), что также означает, что именно парольная фраза защищает зашифрованную резервную копию -
  выбирайте надёжную.
- Опциональное приложение-компаньон Google Drive всегда следует скрывать с помощью HMA-OSS, чтобы оно
  не раскрывало root или разблокированный загрузчик.
