**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | Tiếng Việt | [中文](zh-RECOVERY)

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

> **Languages:** [English](vi-RECOVERY) · [العربية](vi-RECOVERY) · [Čeština](vi-RECOVERY) · [Deutsch](vi-RECOVERY) · [Español](vi-RECOVERY) · [فارسی](vi-RECOVERY) · [Français](vi-RECOVERY) · [हिन्दी](vi-RECOVERY) · [Bahasa Indonesia](vi-RECOVERY) · [Italiano](vi-RECOVERY) · [日本語](vi-RECOVERY) · [한국어](vi-RECOVERY) · [Nederlands](vi-RECOVERY) · [Polski](vi-RECOVERY) · [Português](vi-RECOVERY) · [Русский](vi-RECOVERY) · [Svenska](vi-RECOVERY) · [ไทย](vi-RECOVERY) · [Türkçe](vi-RECOVERY) · [Українська](vi-RECOVERY) · Tiếng Việt · [中文](vi-RECOVERY)

---

# VDBackup, khôi phục một bản backup trên PC (Windows / macOS / Linux)

Các bản backup VDBackup của bạn dùng **các định dạng chuẩn**, nên bạn có thể mở chúng ở bất cứ đâu,
mà không cần module này. Một thư mục backup chứa một `manifest.json`, các APK
(`*.apk.zst`) và các archive dữ liệu (`<item>.tar.zst`, `.tar.gz` hoặc `.tar.lz4`),
tùy chọn được mã hóa với một đuôi `.age`.

**Nếu dữ liệu được mã hóa**, siêu dữ liệu cũng được mã hóa, nên không có gì trong đó rò rỉ cho bất
kỳ ai chỉ có các tập tin. Khi đó thư mục còn chứa `manifest.full.age` (manifest đầy đủ) và hai tập
tin `stub.*.age` nhỏ. Trong trường hợp đó `manifest.json` chỉ là một điểm đánh dấu nhỏ không nhạy
cảm, và các chi tiết thật nằm trong `manifest.full.age`. Mọi thứ khả chuyển (các archive dữ liệu và
`manifest.full.age`) giải mã chỉ bằng **cụm mật khẩu** của bạn, xem bước 1. Các tập tin
`stub.dev.age` / `stub.pass.age` chỉ là bộ nhớ đệm liệt kê trên thiết bị của module. Bạn có thể bỏ
qua chúng trên một PC.

## Các công cụ bạn có thể cần

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (chỉ cho các tập tin `.age`): https://github.com/FiloSottile/age/releases
- `tar` được tích hợp sẵn trong macOS, Linux và Windows 10/11 hiện đại.
- `gzip` được tích hợp sẵn ở mọi nơi, với `.tar.gz` bạn không cần gì thêm.

## 1. Giải mã (chỉ khi tập tin kết thúc bằng `.age`)

Cụm mật khẩu (cách khả chuyển, hoạt động trên bất kỳ PC nào chỉ với cụm mật khẩu của bạn):

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

Làm tương tự cho mỗi tập tin `*.age` (các APK và các archive dữ liệu). Nếu bản backup được mã hóa,
hãy giải mã `manifest.full.age` theo cùng cách để đọc manifest đầy đủ:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. Giải nén + trích xuất

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd đọc được lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

Các APK chỉ là các tập tin APK (ZIP) được nén bằng zstd:

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## Ghi chú

- Các tập tin được trích xuất giữ các đường dẫn tương đối của chúng, context SELinux, uid/gid và modes
  nằm bên trong tar (và chỉ được áp dụng lại đúng khi bạn restore trên Android).
- `manifest.json` mô tả chính xác mỗi tập tin là gì, phiên bản ứng dụng và
  chủ sở hữu/context gốc. Nó là nguồn chân lý. Với một bản backup được mã hóa, manifest đầy đủ là
  `manifest.full.age` (giải mã nó như ở bước 1), và `manifest.json` dạng văn bản thuần chỉ là một điểm
  đánh dấu nhỏ và không mang dữ liệu nhạy cảm.
- Không có gì ở đây bị gắn với một thiết bị cụ thể: cùng cụm mật khẩu hoạt động trên bất kỳ
  máy nào.

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VD171. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
