**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | Türkçe | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](tr-SECURITY) · [العربية](tr-SECURITY) · [Čeština](tr-SECURITY) · [Deutsch](tr-SECURITY) · [Español](tr-SECURITY) · [فارسی](tr-SECURITY) · [Français](tr-SECURITY) · [हिन्दी](tr-SECURITY) · [Bahasa Indonesia](tr-SECURITY) · [Italiano](tr-SECURITY) · [日本語](tr-SECURITY) · [한국어](tr-SECURITY) · [Nederlands](tr-SECURITY) · [Polski](tr-SECURITY) · [Português](tr-SECURITY) · [Русский](tr-SECURITY) · [Svenska](tr-SECURITY) · [ไทย](tr-SECURITY) · Türkçe · [Українська](tr-SECURITY) · [Tiếng Việt](tr-SECURITY) · [中文](tr-SECURITY)

---

# Güvenlik Politikası

VDBackup root olarak çalışır ve verilerinizi ve (isteğe bağlı olarak) kimlik
bilgilerinizi ve şifreleme parolalarınızı işler. Güvenliği ciddiye alıyoruz.

## Bir güvenlik açığını bildirme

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

Açık bir açıklama ve mümkünse yeniden üretme adımlarını ekleyin. Elimizden geldiğince
çabuk yanıt vereceğiz ve isterseniz size atıfta bulunacağız.

## Kapsam notları

- Kimlik bilgileri ve parolalar beklemede şifreli olarak saklanır ve asla düz metin
  olarak yazılmaz. Yedekler asla cihaza bağlı donanım anahtarlarına bağlanmaz (böylece
  taşınabilir kalırlar), bu da şifreli bir yedeği parolanın koruduğu anlamına gelir -
  güçlü bir parola seçin.
- Bu kimlik bilgileri, yeniden başlatmadan sonraki ilk kilit açmaya kadar kilitli kalan kimlik bilgisiyle şifreli depolamada (`/data/misc_ce`) bulunur, bu nedenle `/data/adb`'nin aksine o açılmadan önce asla okunamaz. Bir modül güncellemesi eski kopyaları oraya kalıcı olarak taşır (orijinali silmeden önce her birini doğrular) ve yeniden kurulumlar arasında kalıcıdır.
- Yerel bir yedek hedefi de beklemede şifreli kalmalıdır: yalnızca dahili ve çıkarılabilir kullanıcı depolaması izinlidir, asla `/data/adb`, `/data/system` ya da ilk kilit açmadan önce okunabilen başka yollar ve asla bir `..` geçişi. Çıkarılabilir SD/USB beklemede hiç şifreli değildir, bu yüzden bunun için yedek şifrelemesini açmanız konusunda uyarılırsınız (engellenmezsiniz).
- İsteğe bağlı Google Drive yardımcı uygulaması, root'u veya kilidi açılmış bir
  önyükleyiciyi ifşa etmemesi için her zaman [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) ile gizlenmelidir.
- Geri yükleme root olarak çalışır, bu yüzden herhangi bir şey yazılmadan önce her arşiv
  denetlenir: içeriği hedefinin dışını gösteren bir yedek (mutlak bir yol veya bir `..`
  bileşeni) reddedilir ve arşivin tamamı onaylanana kadar hiçbir dosya çıkarılmaz.
- Her önceden derlenmiş ikili dosya ve kütüphane, kaydedilmiş bir SHA-256 ile sabitlenmiş genel bir
  upstream'e kadar izlenebilir ve manifest cihazda birlikte gelir, böylece paketlenmiş yük denetlenebilir
  ve yeniden üretilebilir. Bkz. [BINARIES.md](tr-BINARIES).

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
