**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | Tiếng Việt | [中文](zh-SECURITY)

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

> **Languages:** [English](vi-SECURITY) · [العربية](vi-SECURITY) · [Čeština](vi-SECURITY) · [Deutsch](vi-SECURITY) · [Español](vi-SECURITY) · [فارسی](vi-SECURITY) · [Français](vi-SECURITY) · [हिन्दी](vi-SECURITY) · [Bahasa Indonesia](vi-SECURITY) · [Italiano](vi-SECURITY) · [日本語](vi-SECURITY) · [한국어](vi-SECURITY) · [Nederlands](vi-SECURITY) · [Polski](vi-SECURITY) · [Português](vi-SECURITY) · [Русский](vi-SECURITY) · [Svenska](vi-SECURITY) · [ไทย](vi-SECURITY) · [Türkçe](vi-SECURITY) · [Українська](vi-SECURITY) · Tiếng Việt · [中文](vi-SECURITY)

---

# Chính sách bảo mật

VDBackup chạy với quyền root và xử lý dữ liệu của bạn cùng (tùy chọn) thông tin đăng nhập và
cụm mật khẩu mã hóa của bạn. Chúng tôi coi trọng vấn đề bảo mật.

## Báo cáo một lỗ hổng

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

Hãy kèm theo một mô tả rõ ràng và, nếu có thể, các bước để tái hiện. Chúng tôi sẽ phản hồi
sớm nhất có thể và ghi công bạn nếu bạn muốn.

## Ghi chú về phạm vi

- Thông tin đăng nhập và cụm mật khẩu được lưu trữ ở dạng mã hóa khi nghỉ và không bao giờ được ghi dưới
  dạng văn bản thuần. Các bản backup không bao giờ gắn với các khóa phần cứng gắn liền thiết bị (nên chúng vẫn
  có tính di động), điều này cũng có nghĩa cụm mật khẩu là thứ bảo vệ một bản backup đã mã hóa -
  hãy chọn một cụm mật khẩu mạnh.
- Các thông tin xác thực đó nằm trên bộ nhớ mã hóa bằng thông tin xác thực (`/data/misc_ce`), bị khóa cho đến lần mở khóa đầu tiên sau khi khởi động lại, nên không bao giờ đọc được trước lần mở khóa đó, khác với `/data/adb`. Một bản cập nhật mô-đun chuyển các bản sao cũ sang đó vĩnh viễn (xác minh từng tệp trước khi xóa bản gốc), và chúng vẫn tồn tại qua các lần cài lại.
- Một đích sao lưu cục bộ tự nó phải được mã hóa khi ở trạng thái nghỉ: chỉ cho phép bộ nhớ người dùng trong máy và rời, không bao giờ `/data/adb`, `/data/system` hay các đường dẫn khác đọc được trước lần mở khóa đầu tiên, và không bao giờ là một lần duyệt `..`. SD/USB rời hoàn toàn không được mã hóa khi nghỉ, nên bạn được cảnh báo (không bị chặn) để bật mã hóa sao lưu cho nó.
- Ứng dụng đồng hành Google Drive tùy chọn luôn phải được ẩn bằng [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) để nó không
  làm lộ root hay bootloader đã mở khóa.
- Việc khôi phục chạy với quyền root, nên mọi kho lưu trữ đều được kiểm tra trước khi ghi bất
  cứ thứ gì: một bản backup có nội dung trỏ ra ngoài đích của nó (một đường dẫn tuyệt đối hoặc
  một thành phần `..`) sẽ bị từ chối, và không tệp nào được giải nén cho đến khi toàn bộ kho
  lưu trữ được chấp thuận.
- Mọi tệp nhị phân và thư viện dựng sẵn đều có thể truy vết tới một nguồn thượng nguồn công khai đã ghim
  với một SHA-256 được ghi lại, và bản kê khai được đóng gói trên thiết bị, nên tải trọng đi kèm có thể
  được kiểm toán và tái tạo. Xem [BINARIES.md](vi-BINARIES).

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VD171. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
