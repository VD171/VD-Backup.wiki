**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | Português | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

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

> **Languages:** [English](pt-RECOVERY) · [العربية](pt-RECOVERY) · [Čeština](pt-RECOVERY) · [Deutsch](pt-RECOVERY) · [Español](pt-RECOVERY) · [فارسی](pt-RECOVERY) · [Français](pt-RECOVERY) · [हिन्दी](pt-RECOVERY) · [Bahasa Indonesia](pt-RECOVERY) · [Italiano](pt-RECOVERY) · [日本語](pt-RECOVERY) · [한국어](pt-RECOVERY) · [Nederlands](pt-RECOVERY) · [Polski](pt-RECOVERY) · Português · [Русский](pt-RECOVERY) · [Svenska](pt-RECOVERY) · [ไทย](pt-RECOVERY) · [Türkçe](pt-RECOVERY) · [Українська](pt-RECOVERY) · [Tiếng Việt](pt-RECOVERY) · [中文](pt-RECOVERY)

---

# VDBackup, recuperar um backup num PC (Windows / macOS / Linux)

Seus backups do VDBackup usam **formatos padrão**, então você pode abri-los em qualquer lugar,
sem este módulo. Uma pasta de backup contém um `manifest.json`, os APKs
(`*.apk.zst`) e os archives de dados (`<item>.tar.zst`, `.tar.gz` ou `.tar.lz4`),
opcionalmente cifrados com um `.age` final.

**Se os dados estiverem cifrados**, os metadados também são cifrados, então nada deles vaza
para quem tiver apenas os arquivos. A pasta então também contém `manifest.full.age` (o
manifesto completo) e dois pequenos arquivos `stub.*.age`. Nesse caso o `manifest.json` é
apenas um marcador fino e não sensível, e os detalhes reais estão em `manifest.full.age`. Tudo
que é portátil (os archives de dados e o `manifest.full.age`) se decifra apenas com a sua
**senha**, veja o passo 1. Os arquivos `stub.dev.age` / `stub.pass.age` são apenas o cache de
listagem do módulo no dispositivo. Você pode ignorá-los num PC.

## Ferramentas que você pode precisar

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (só para arquivos `.age`): https://github.com/FiloSottile/age/releases
- `tar` já vem embutido no macOS, Linux e no Windows 10/11 moderno.
- `gzip` já vem embutido em todo lugar, para `.tar.gz` você não precisa de nada extra.

## 1. Decifrar (só se o arquivo terminar com `.age`)

Senha (a forma portátil, funciona em qualquer PC apenas com a sua senha):

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

Faça o mesmo para cada arquivo `*.age` (APKs e archives de dados). Se o backup estiver
cifrado, decifre o `manifest.full.age` da mesma forma para ler o manifesto completo:

```
age -d -o manifest.json  manifest.full.age    # the full, readable manifest
```

## 2. Descomprimir + extrair

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd lê lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

APKs são apenas arquivos APK (ZIP) comprimidos com zstd:

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## Notas

- Arquivos extraídos mantêm seus caminhos relativos, o contexto SELinux, uid/gid e modes
  estão dentro do tar (e são reaplicados adequadamente só quando você restaura no Android).
- `manifest.json` descreve exatamente o que cada arquivo é, a versão do app e o
  owner/contexto original. Ele é a fonte da verdade. Para um backup cifrado o manifesto
  completo é o `manifest.full.age` (decifre-o como no passo 1), e o `manifest.json` em texto
  claro é apenas um pequeno marcador e não carrega nenhum dado sensível.
- Nada aqui é atrelado a um dispositivo específico: a mesma senha funciona em qualquer
  máquina.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VD171. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
