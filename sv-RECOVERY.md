**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | Svenska | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

---

# VDBackup, återskapa en säkerhetskopia på en PC (Windows / macOS / Linux)

Dina VDBackup-säkerhetskopior använder **standardformat**, så du kan öppna dem var som helst,
utan den här modulen. En säkerhetskopiemapp innehåller en `manifest.json`, APK:erna
(`*.apk.zst`) och data-arkiven (`<item>.tar.zst`, `.tar.gz` eller `.tar.lz4`),
valfritt krypterade med ett avslutande `.age`.

**Om datan är krypterad** är metadatan också krypterad, så inget av den läcker till någon som
bara har filerna. Mappen innehåller då även `manifest.full.age` (det fullständiga manifestet) och
två små `stub.*.age`-filer. `manifest.json` är i så fall bara en liten icke-känslig markör; de
verkliga detaljerna finns i `manifest.full.age`. Allt portabelt (data-arkiven och
`manifest.full.age`) dekrypteras med bara din **lösenfras** - se steg 1. Filerna `stub.dev.age` /
`stub.pass.age` är bara modulens listningscache på enheten; du kan ignorera dem på en PC.

## Verktyg du kan behöva

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (endast för `.age`-filer): https://github.com/FiloSottile/age/releases
- `tar` är inbyggt i macOS, Linux och moderna Windows 10/11.
- `gzip` är inbyggt överallt, för `.tar.gz` behöver du inget extra.

## 1. Dekryptera (endast om filen slutar med `.age`)

Lösenfras (det portabla sättet - fungerar på vilken PC som helst med bara din lösenfras):

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

Gör samma sak för varje `*.age`-fil (APK:er och data-arkiv). Om säkerhetskopian är krypterad,
dekryptera `manifest.full.age` på samma sätt för att läsa det fullständiga manifestet:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. Dekomprimera + extrahera

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd läser lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

APK:er är bara zstd-komprimerade APK- (ZIP-) filer:

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## Noteringar

- Extraherade filer behåller sina relativa sökvägar, SELinux-kontexten, uid/gid och modes
  finns inuti tar-filen (och återtillämpas ordentligt endast när du återställer på Android).
- `manifest.json` beskriver exakt vad varje fil är, app-versionen och den
  ursprungliga ägaren/kontexten. Det är sanningskällan. För en krypterad säkerhetskopia är det
  fullständiga manifestet `manifest.full.age` (dekryptera det som i steg 1); klartext-
  `manifest.json` är bara en liten markör och bär ingen känslig data.
- Inget här är bundet till en specifik enhet: samma lösenfras fungerar på vilken
  maskin som helst.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
