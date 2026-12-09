**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | فارسی | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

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

> **Languages:** [English](fa-RECOVERY) · [العربية](fa-RECOVERY) · [Čeština](fa-RECOVERY) · [Deutsch](fa-RECOVERY) · [Español](fa-RECOVERY) · فارسی · [Français](fa-RECOVERY) · [हिन्दी](fa-RECOVERY) · [Bahasa Indonesia](fa-RECOVERY) · [Italiano](fa-RECOVERY) · [日本語](fa-RECOVERY) · [한국어](fa-RECOVERY) · [Nederlands](fa-RECOVERY) · [Polski](fa-RECOVERY) · [Português](fa-RECOVERY) · [Русский](fa-RECOVERY) · [Svenska](fa-RECOVERY) · [ไทย](fa-RECOVERY) · [Türkçe](fa-RECOVERY) · [Українська](fa-RECOVERY) · [Tiếng Việt](fa-RECOVERY) · [中文](fa-RECOVERY)

---

# VDBackup, بازیابی یک بکاپ روی یک کامپیوتر (ویندوز / مک‌او‌اس / لینوکس)

بکاپ‌های VDBackup شما از **فرمت‌های استاندارد** استفاده می‌کنند، پس می‌توانید آن‌ها را هر جا،
بدون این ماژول، باز کنید. یک پوشه بکاپ شامل یک `manifest.json`، APK‌ها
(`*.apk.zst`) و آرشیوهای داده (`<item>.tar.zst`، `.tar.gz` یا `.tar.lz4`) است،
به‌صورت اختیاری رمزنگاری‌شده با یک `.age` دنباله‌ای.

**اگر داده رمزنگاری‌شده باشد**، فراداده هم رمزنگاری می‌شود، پس هیچ بخشی از آن به کسی که فقط
فایل‌ها را دارد درز نمی‌کند. آنگاه پوشه `manifest.full.age` (مانیفست کامل) و دو فایل کوچک
`stub.*.age` را هم نگه می‌دارد. در این حالت `manifest.json` فقط یک نشانگر کوچک و غیرحساس است، و
جزئیات واقعی در `manifest.full.age` هستند. هر چیز قابل‌حمل (آرشیوهای داده و `manifest.full.age`)
فقط با **عبارت‌عبور** شما رمزگشایی می‌شود, گام ۱ را ببینید. فایل‌های `stub.dev.age` / `stub.pass.age`
فقط کش فهرست‌سازی روی‌دستگاهِ ماژول هستند. روی یک کامپیوتر می‌توانید نادیده‌شان بگیرید.

## ابزارهایی که ممکن است نیاز داشته باشید

- **zstd**: https://github.com/facebook/zstd/releases  (مک‌او‌اس: `brew install zstd`؛ لینوکس: `apt install zstd`)
- **age** (فقط برای فایل‌های `.age`): https://github.com/FiloSottile/age/releases
- `tar` در مک‌او‌اس، لینوکس و ویندوز ۱۰/۱۱ مدرن توکار است.
- `gzip` همه جا توکار است؛ برای `.tar.gz` به چیز اضافی نیاز ندارید.

## 1. رمزگشایی (فقط اگر فایل به `.age` ختم شود)

عبارت‌عبور (راه قابل‌حمل, روی هر کامپیوتری فقط با عبارت‌عبور شما کار می‌کند):

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

همین کار را برای هر فایل `*.age` انجام دهید (APK‌ها و آرشیوهای داده). اگر بکاپ رمزنگاری‌شده باشد،
برای خواندن مانیفست کامل، `manifest.full.age` را به همان شیوه رمزگشایی کنید:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. فشرده‌گشایی + استخراج

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd فرمت lz4 را می‌خواند):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

APK‌ها فقط فایل‌های APK (ZIP) فشرده‌شده با zstd هستند:

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## نکات

- فایل‌های استخراج‌شده مسیرهای نسبی‌شان را نگه می‌دارند؛ کانتکست SELinux، uid/gid و modes
  درون tar هستند (و فقط زمانی که روی اندروید بازیابی می‌کنید به‌درستی دوباره اعمال می‌شوند).
- `manifest.json` دقیقاً توصیف می‌کند که هر فایل چیست، نسخه اپ و
  مالک/کانتکست اصلی. منبع حقیقت است. برای یک بکاپ رمزنگاری‌شده، مانیفست کامل
  `manifest.full.age` است (آن را مانند گام ۱ رمزگشایی کنید)، و `manifest.json` ساده فقط یک
  نشانگر کوچک است و هیچ داده حساسی ندارد.
- هیچ چیز اینجا به یک دستگاه خاص گره نخورده است: همان عبارت‌عبور روی هر ماشینی کار می‌کند.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
