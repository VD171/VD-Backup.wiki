**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | Español | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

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

> **Languages:** [English](es-RECOVERY) · [العربية](es-RECOVERY) · [Čeština](es-RECOVERY) · [Deutsch](es-RECOVERY) · Español · [فارسی](es-RECOVERY) · [Français](es-RECOVERY) · [हिन्दी](es-RECOVERY) · [Bahasa Indonesia](es-RECOVERY) · [Italiano](es-RECOVERY) · [日本語](es-RECOVERY) · [한국어](es-RECOVERY) · [Nederlands](es-RECOVERY) · [Polski](es-RECOVERY) · [Português](es-RECOVERY) · [Русский](es-RECOVERY) · [Svenska](es-RECOVERY) · [ไทย](es-RECOVERY) · [Türkçe](es-RECOVERY) · [Українська](es-RECOVERY) · [Tiếng Việt](es-RECOVERY) · [中文](es-RECOVERY)

---

# VDBackup, recuperar un backup en un PC (Windows / macOS / Linux)

Tus backups de VDBackup usan **formatos estándar**, así que puedes abrirlos en cualquier parte,
sin este módulo. Una carpeta de backup contiene un `manifest.json`, los APK
(`*.apk.zst`) y los archivos de datos (`<item>.tar.zst`, `.tar.gz` o `.tar.lz4`),
opcionalmente cifrados con una `.age` al final.

**Si los datos están cifrados**, los metadatos también lo están, así que nada de ellos se
filtra a quien solo tenga los archivos. La carpeta entonces contiene además `manifest.full.age`
(el manifest completo) y dos pequeños archivos `stub.*.age`. En ese caso `manifest.json` es solo
un marcador diminuto no sensible, y los detalles reales están en `manifest.full.age`. Todo lo
portable (los archivos de datos y `manifest.full.age`) se descifra con solo tu **frase de
cifrado**, ver el paso 1. Los archivos `stub.dev.age` / `stub.pass.age` son solo la caché de
listado en el dispositivo del módulo. Puedes ignorarlos en un PC.

## Herramientas que podrías necesitar

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (solo para archivos `.age`): https://github.com/FiloSottile/age/releases
- `tar` está integrado en macOS, Linux y Windows 10/11 modernos.
- `gzip` está integrado en todas partes, para `.tar.gz` no necesitas nada extra.

## 1. Descifrar (solo si el archivo termina en `.age`)

Frase de cifrado (la vía portable, funciona en cualquier PC con solo tu frase de cifrado):

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

Haz lo mismo para cada archivo `*.age` (APK y archivos de datos). Si el backup está cifrado,
descifra `manifest.full.age` de la misma forma para leer el manifest completo:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. Descomprimir + extraer

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd lee lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

Los APK son solo archivos APK (ZIP) comprimidos con zstd:

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## Notas

- Los archivos extraídos conservan sus rutas relativas, el contexto SELinux, uid/gid y modos
  están dentro del tar (y se reaplican correctamente solo cuando restauras en Android).
- `manifest.json` describe exactamente qué es cada archivo, la versión de la app y el
  propietario/contexto original. Es la fuente de verdad. Para un backup cifrado, el manifest
  completo es `manifest.full.age` (descífralo como en el paso 1), y el `manifest.json` en texto
  claro es solo un marcador pequeño y no contiene datos sensibles.
- Nada aquí está atado a un dispositivo específico: la misma frase de cifrado funciona en cualquier
  máquina.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VD171. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
