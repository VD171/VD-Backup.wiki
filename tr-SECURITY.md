**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | Türkçe | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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
- **Telegram:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Açık bir açıklama ve mümkünse yeniden üretme adımlarını ekleyin. Elimizden geldiğince
çabuk yanıt vereceğiz ve isterseniz size atıfta bulunacağız.

## Kapsam notları

- Kimlik bilgileri ve parolalar beklemede şifreli olarak saklanır ve asla düz metin
  olarak yazılmaz. Yedekler asla cihaza bağlı donanım anahtarlarına bağlanmaz (böylece
  taşınabilir kalırlar), bu da şifreli bir yedeği parolanın koruduğu anlamına gelir -
  güçlü bir parola seçin.
- İsteğe bağlı Google Drive yardımcı uygulaması, root'u veya kilidi açılmış bir
  önyükleyiciyi ifşa etmemesi için her zaman [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) ile gizlenmelidir.
- Geri yükleme root olarak çalışır, bu yüzden herhangi bir şey yazılmadan önce her arşiv
  denetlenir: içeriği hedefinin dışını gösteren bir yedek (mutlak bir yol veya bir `..`
  bileşeni) reddedilir ve arşivin tamamı onaylanana kadar hiçbir dosya çıkarılmaz.
- Her önceden derlenmiş ikili dosya ve kütüphane, kaydedilmiş bir SHA-256 ile sabitlenmiş genel bir
  upstream'e kadar izlenebilir ve manifest cihazda birlikte gelir, böylece paketlenmiş yük denetlenebilir
  ve yeniden üretilebilir. Bkz. [BINARIES.md](tr-BINARIES).

*Bu belge Claude (Anthropic) ile oluşturuldu ve VD171 tarafından sürdürülüyor. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır - bkz. [CONTRIBUTING.md](tr-CONTRIBUTING).*
