**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | Українська | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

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

> **Languages:** [English](uk-RECOVERY) · [العربية](uk-RECOVERY) · [Čeština](uk-RECOVERY) · [Deutsch](uk-RECOVERY) · [Español](uk-RECOVERY) · [فارسی](uk-RECOVERY) · [Français](uk-RECOVERY) · [हिन्दी](uk-RECOVERY) · [Bahasa Indonesia](uk-RECOVERY) · [Italiano](uk-RECOVERY) · [日本語](uk-RECOVERY) · [한국어](uk-RECOVERY) · [Nederlands](uk-RECOVERY) · [Polski](uk-RECOVERY) · [Português](uk-RECOVERY) · [Русский](uk-RECOVERY) · [Svenska](uk-RECOVERY) · [ไทย](uk-RECOVERY) · [Türkçe](uk-RECOVERY) · Українська · [Tiếng Việt](uk-RECOVERY) · [中文](uk-RECOVERY)

---

# VDBackup: відновлення резервної копії на ПК (Windows / macOS / Linux)

Ваші резервні копії VDBackup використовують **стандартні формати**, тож ви можете відкрити їх будь-де,
без цього модуля. Тека резервної копії містить `manifest.json`, APK
(`*.apk.zst`) та архіви даних (`<item>.tar.zst`, `.tar.gz` або `.tar.lz4`),
за бажанням зашифровані кінцевим `.age`.

**Якщо дані зашифровані**, метадані теж зашифровані, тож нічого з них не витікає до того, хто має
лише файли. Тоді тека також містить `manifest.full.age` (повний маніфест) і два невеликі файли
`stub.*.age`. `manifest.json` у цьому випадку лише крихітний нечутливий маркер, а справжні деталі
містяться в `manifest.full.age`. Усе портативне (архіви даних і `manifest.full.age`)
розшифровується лише вашою **парольною фразою**, див. крок 1. Файли `stub.dev.age` /
`stub.pass.age`, це лише кеш списку модуля на пристрої. На ПК їх можна ігнорувати.

## Інструменти, які можуть знадобитися

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (лише для файлів `.age`): https://github.com/FiloSottile/age/releases
- `tar` вбудовано в macOS, Linux і сучасні Windows 10/11.
- `gzip` вбудовано скрізь, для `.tar.gz` вам не потрібно нічого додаткового.

## 1. Розшифрування (лише якщо файл закінчується на `.age`)

Парольна фраза (портативний спосіб, працює на будь-якому ПК лише з вашою парольною фразою):

```
age -d -o data.tar.zst  data.tar.zst.age      # age запитає парольну фразу
```

Зробіть те саме для кожного файлу `*.age` (APK та архівів даних). Якщо резервна копія
зашифрована, розшифруйте `manifest.full.age` так само, щоб прочитати повний маніфест:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. Розпакування + видобування

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # видобуває файли
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd читає lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

APK: це просто стиснені zstd файли APK (ZIP):

```
zstd -d base.apk.zst            # -> base.apk  (звичайний встановлюваний APK)
```

## Нотатки

- Видобуті файли зберігають свої відносні шляхи, контекст SELinux, uid/gid та режими
  містяться всередині tar (і правильно застосовуються лише коли ви відновлюєте на Android).
- `manifest.json` описує точно, чим є кожен файл, версію застосунку та
  початкового власника/контекст. Це джерело істини. Для зашифрованої резервної копії повний
  маніфест, це `manifest.full.age` (розшифруйте його, як у кроці 1), а незашифрований
  `manifest.json`, лише невеликий маркер і не несе чутливих даних.
- Ніщо тут не прив'язане до конкретного пристрою: та сама парольна фраза працює на будь-якій
  машині.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
