**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | Українська | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](uk-SECURITY) · [العربية](uk-SECURITY) · [Čeština](uk-SECURITY) · [Deutsch](uk-SECURITY) · [Español](uk-SECURITY) · [فارسی](uk-SECURITY) · [Français](uk-SECURITY) · [हिन्दी](uk-SECURITY) · [Bahasa Indonesia](uk-SECURITY) · [Italiano](uk-SECURITY) · [日本語](uk-SECURITY) · [한국어](uk-SECURITY) · [Nederlands](uk-SECURITY) · [Polski](uk-SECURITY) · [Português](uk-SECURITY) · [Русский](uk-SECURITY) · [Svenska](uk-SECURITY) · [ไทย](uk-SECURITY) · [Türkçe](uk-SECURITY) · Українська · [Tiếng Việt](uk-SECURITY) · [中文](uk-SECURITY)

---

# Політика безпеки

VDBackup працює з правами root і обробляє ваші дані та (за бажанням) ваші облікові дані й
парольні фрази шифрування. Ми ставимося до безпеки серйозно.

## Повідомлення про вразливість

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

Додайте чіткий опис і, за можливості, кроки для відтворення. Ми відповімо, щойно
зможемо, і згадаємо вас за бажанням.

## Зауваження щодо обсягу

- Облікові дані та парольні фрази зберігаються зашифрованими у стані спокою й ніколи не пишуться
  відкритим текстом. Резервні копії ніколи не прив'язуються до апаратних ключів пристрою (тож вони лишаються
  портативними), а це також означає, що саме парольна фраза захищає зашифровану резервну копію -
  обирайте надійну.
- Ці облікові дані лежать на сховищі, зашифрованому обліковими даними (`/data/misc_ce`), заблокованому до першого розблокування після перезавантаження, тож вони ніколи не читаються до цього розблокування, на відміну від `/data/adb`. Оновлення модуля остаточно переносить туди будь-які застарілі копії (перевіряючи кожну перед видаленням оригіналу), і вони зберігаються між перевстановленнями.
- Локальне призначення резервної копії саме має лишатися зашифрованим у стані спокою: дозволено лише внутрішнє та знімне користувацьке сховище, ніколи `/data/adb`, `/data/system` чи інші шляхи, читані до першого розблокування, і ніколи не обхід через `..`. Знімні SD/USB не шифруються у стані спокою, тож вас попереджають (а не блокують) увімкнути для них шифрування резервних копій.
- Опційний компаньйон Google Drive слід завжди ховати за допомогою [HMA-OSS](https://github.com/frknkrc44/HMA-OSS), щоб він
  не викривав root чи розблокований завантажувач.
- Відновлення працює з правами root, тож кожен архів перевіряється перед тим, як щось записати: резервна
  копія, вміст якої вказує поза межі цілі (абсолютний шлях або компонент `..`),
  відхиляється, і жоден файл не розпаковується, доки весь архів не пройде перевірку.
- Кожен попередньо зібраний бінарник і бібліотека простежуються до зафіксованого публічного upstream із
  записаним SHA-256, а маніфест постачається на пристрої, тож вбудований вміст можна
  перевірити й відтворити. Див. [BINARIES.md](uk-BINARIES).

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
