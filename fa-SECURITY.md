**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | فارسی | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](fa-SECURITY) · [العربية](fa-SECURITY) · [Čeština](fa-SECURITY) · [Deutsch](fa-SECURITY) · [Español](fa-SECURITY) · فارسی · [Français](fa-SECURITY) · [हिन्दी](fa-SECURITY) · [Bahasa Indonesia](fa-SECURITY) · [Italiano](fa-SECURITY) · [日本語](fa-SECURITY) · [한국어](fa-SECURITY) · [Nederlands](fa-SECURITY) · [Polski](fa-SECURITY) · [Português](fa-SECURITY) · [Русский](fa-SECURITY) · [Svenska](fa-SECURITY) · [ไทย](fa-SECURITY) · [Türkçe](fa-SECURITY) · [Українська](fa-SECURITY) · [Tiếng Việt](fa-SECURITY) · [中文](fa-SECURITY)

---

# سیاست امنیتی

VDBackup به عنوان روت اجرا می‌شود و با داده شما و (به‌صورت اختیاری) اعتبارنامه‌ها و
عبارت‌عبورهای رمزنگاری شما سروکار دارد. ما امنیت را جدی می‌گیریم.

## گزارش یک آسیب‌پذیری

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

یک توضیح روشن و، در صورت امکان، گام‌های بازتولید را بگنجانید. ما در اسرع وقتی که
بتوانیم پاسخ خواهیم داد و اگر بخواهید از شما قدردانی می‌کنیم.

## نکات دامنه

- اعتبارنامه‌ها و عبارت‌عبورها در حالت استراحت رمزنگاری‌شده ذخیره می‌شوند و هرگز به صورت
  متن ساده نوشته نمی‌شوند. بکاپ‌ها هرگز به کلیدهای سخت‌افزاری مقید به دستگاه گره نمی‌خورند (پس
  قابل‌حمل می‌مانند)، که همچنین یعنی عبارت‌عبور چیزی است که از یک بکاپ رمزنگاری‌شده محافظت می‌کند -
  یک عبارت قوی انتخاب کنید.
- این اعتبارنامه‌ها روی حافظهٔ رمزگذاری‌شده با اعتبارنامه (`/data/misc_ce`) قرار دارند که تا نخستین باز کردن قفل پس از راه‌اندازی مجدد قفل است، پس برخلاف `/data/adb` پیش از آن هرگز خواندنی نیستند. به‌روزرسانی ماژول نسخه‌های قدیمی را به‌طور دائم به آنجا می‌برد (هر فایل پیش از حذف نسخهٔ اصلی بررسی می‌شود) و میان نصب‌های دوباره باقی می‌مانند.
- یک مقصد پشتیبان محلی خودش باید در حالت سکون رمزگذاری‌شده بماند: فقط حافظهٔ کاربر داخلی و جداشدنی مجاز است، هرگز `/data/adb`، `/data/system` یا مسیرهای دیگر خواندنی پیش از نخستین باز شدن قفل، و هرگز پیمایش `..`. رسانهٔ جداشدنی SD/USB در حالت سکون رمزگذاری نمی‌شود، پس به شما هشدار داده می‌شود (نه مسدود) که رمزگذاری پشتیبان را برایش روشن کنید.
- اپ همراه اختیاری Google Drive باید همیشه با [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) پنهان شود تا
  روت یا یک بوت‌لودر بازشده را آشکار نکند.
- بازیابی با دسترسی روت اجرا می‌شود، پس هر آرشیو پیش از نوشتن هر چیزی بررسی می‌شود: هر
  بکاپی که محتوایش به بیرون از هدفش اشاره کند (یک مسیر مطلق یا یک جزء `..`) رد می‌شود و
  هیچ فایلی استخراج نمی‌شود تا کل آرشیو تأیید گردد.
- هر فایل باینری و کتابخانهٔ از پیش‌ساخته تا یک مبدأ عمومی پین‌شده با SHA-256 ثبت‌شده قابل ردیابی است،
  و مانیفست روی دستگاه همراه می‌آید، به‌طوری که بار همراه‌شده می‌تواند حسابرسی و بازتولید شود.
  [BINARIES.md](fa-BINARIES) را ببینید.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است، به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
