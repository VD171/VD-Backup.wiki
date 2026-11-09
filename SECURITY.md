**Languages:** English | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Security Policy

VDBackup runs as root and handles your data and (optionally) your credentials and
encryption passphrases. We take security seriously.

## Reporting a vulnerability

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

Include a clear description and, if possible, steps to reproduce. We will respond as
soon as we can and credit you if you wish.

## Scope notes

- Credentials and passphrases are stored encrypted at rest and are never written in
  clear text. Backups are never tied to device-bound hardware keys (so they stay
  portable), which also means the passphrase is what protects an encrypted backup -
  choose a strong one.
- The optional Google Drive companion app should always be hidden with [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) so it
  does not reveal root or an unlocked bootloader.
- Restore runs as root, so every archive is checked before anything is written: a
  backup whose contents point outside their target (an absolute path or a `..`
  component) is refused, and no file is extracted until the whole archive is cleared.
- Every prebuilt binary and library is traceable to a pinned public upstream with a
  recorded SHA-256, and the manifest ships on-device, so the bundled payload can be
  audited and reproduced. See [docs/BINARIES.md](BINARIES).

*This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome - see [CONTRIBUTING.md](CONTRIBUTING).*
