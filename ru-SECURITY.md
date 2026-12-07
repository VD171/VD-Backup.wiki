**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | Русский | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ru-SECURITY) · [العربية](ru-SECURITY) · [Čeština](ru-SECURITY) · [Deutsch](ru-SECURITY) · [Español](ru-SECURITY) · [فارسی](ru-SECURITY) · [Français](ru-SECURITY) · [हिन्दी](ru-SECURITY) · [Bahasa Indonesia](ru-SECURITY) · [Italiano](ru-SECURITY) · [日本語](ru-SECURITY) · [한국어](ru-SECURITY) · [Nederlands](ru-SECURITY) · [Polski](ru-SECURITY) · [Português](ru-SECURITY) · Русский · [Svenska](ru-SECURITY) · [ไทย](ru-SECURITY) · [Türkçe](ru-SECURITY) · [Українська](ru-SECURITY) · [Tiếng Việt](ru-SECURITY) · [中文](ru-SECURITY)

---

# Политика безопасности

VDBackup работает от имени root и обрабатывает ваши данные и (опционально) ваши учётные данные и
парольные фразы шифрования. Мы относимся к безопасности серьёзно.

## Сообщение об уязвимости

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

Приложите ясное описание и, если возможно, шаги для воспроизведения. Мы ответим как
можно скорее и укажем ваше авторство, если вы того пожелаете.

## Замечания по области действия

- Учётные данные и парольные фразы хранятся зашифрованными в состоянии покоя и никогда не записываются в
  открытом виде. Резервные копии никогда не привязываются к аппаратным ключам устройства (чтобы они оставались
  переносимыми), что также означает, что именно парольная фраза защищает зашифрованную резервную копию -
  выбирайте надёжную.
- Эти учётные данные хранятся в хранилище с шифрованием по учётным данным (`/data/misc_ce`), заблокированном до первой разблокировки после перезагрузки, поэтому до неё никогда не читаются, в отличие от `/data/adb`. Обновление модуля переносит туда старые копии навсегда (проверяя каждую перед удалением оригинала), и они сохраняются между переустановками.
- Локальное назначение резервной копии само должно оставаться зашифрованным в покое: разрешено только внутреннее и съёмное пользовательское хранилище, но не `/data/adb`, `/data/system` или другие пути, читаемые до первой разблокировки, и не обход `..`. Съёмные SD/USB не шифруются в покое, поэтому вас предупреждают (не блокируют) включить шифрование резервной копии для них.
- Опциональное приложение-компаньон Google Drive всегда следует скрывать с помощью [HMA-OSS](https://github.com/frknkrc44/HMA-OSS), чтобы оно
  не раскрывало root или разблокированный загрузчик.
- Восстановление выполняется от root, поэтому каждый архив проверяется до того, как что-либо
  будет записано: резервная копия, содержимое которой указывает за пределы своей цели
  (абсолютный путь или компонент `..`), отклоняется, и ни один файл не извлекается, пока весь
  архив не будет проверен.
- Каждый предварительно собранный двоичный файл и библиотека прослеживаются до закреплённого публичного
  источника с зафиксированным SHA-256, а манифест поставляется на устройстве, поэтому входящую в комплект
  нагрузку можно проверить и воспроизвести. См. [BINARIES.md](ru-BINARIES).

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VD171. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
