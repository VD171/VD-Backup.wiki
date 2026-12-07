**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | Português | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](pt-SECURITY) · [العربية](pt-SECURITY) · [Čeština](pt-SECURITY) · [Deutsch](pt-SECURITY) · [Español](pt-SECURITY) · [فارسی](pt-SECURITY) · [Français](pt-SECURITY) · [हिन्दी](pt-SECURITY) · [Bahasa Indonesia](pt-SECURITY) · [Italiano](pt-SECURITY) · [日本語](pt-SECURITY) · [한국어](pt-SECURITY) · [Nederlands](pt-SECURITY) · [Polski](pt-SECURITY) · Português · [Русский](pt-SECURITY) · [Svenska](pt-SECURITY) · [ไทย](pt-SECURITY) · [Türkçe](pt-SECURITY) · [Українська](pt-SECURITY) · [Tiếng Việt](pt-SECURITY) · [中文](pt-SECURITY)

---

# Política de Segurança

VDBackup roda como root e lida com os seus dados e (opcionalmente) suas credenciais e
senhas de criptografia. Levamos segurança a sério.

## Reportando uma vulnerabilidade

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/VD-Backup/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **Tópico XDA:** https://xdaforums.com/t/VD-Backup.4807267/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Inclua uma descrição clara e, se possível, passos para reproduzir. Responderemos assim
que pudermos e daremos crédito a você se desejar.

## Notas de escopo

- Credenciais e senhas são armazenadas cifradas em repouso e nunca são gravadas em
  texto claro. Backups nunca são atrelados a chaves de hardware vinculadas ao dispositivo (para que permaneçam
  portáveis), o que também significa que a senha é o que protege um backup cifrado -
  escolha uma forte.
- Essas credenciais ficam em armazenamento credential-encrypted (`/data/misc_ce`), bloqueado até o primeiro desbloqueio após reiniciar, então nunca são legíveis antes desse desbloqueio, ao contrário de `/data/adb`. Uma atualização do módulo move cópias antigas para lá de forma permanente (verificando cada uma antes de remover a original), e elas persistem entre reinstalações.
- Um destino de backup local precisa permanecer criptografado em repouso: só é permitido armazenamento interno e removível do usuário, nunca `/data/adb`, `/data/system` ou outros caminhos legíveis antes do primeiro desbloqueio, e nunca um traversal `..`. Mídia removível SD/USB não é criptografada em repouso, então você é avisado (não bloqueado) para ligar a criptografia do backup nela.
- O app companheiro opcional do Google Drive deve sempre ser ocultado com o [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) para que ele não
  revele root ou um bootloader desbloqueado.
- A restauração roda como root, então todo pacote é verificado antes de qualquer coisa ser
  gravada: um backup cujo conteúdo aponte para fora do seu destino (um caminho absoluto ou
  um componente `..`) é recusado, e nenhum arquivo é extraído enquanto o pacote inteiro não
  for aprovado.
- Todo binário e biblioteca pré-compilados são rastreáveis até um upstream público fixado, com um
  SHA-256 registrado, e o manifesto é embarcado no dispositivo, de modo que o payload empacotado pode
  ser auditado e reproduzido. Veja [BINARIES.md](pt-BINARIES).

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VD171. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
