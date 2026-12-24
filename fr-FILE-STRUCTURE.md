**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | Français | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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


# Structure des fichiers

Une carte commentée du dépôt, pour savoir par où commencer.

```
VD-Backup/
├── module/                         # the flashable module (this IS the zip root)
│   ├── module.prop                 # id, name, version (v1.0, v1.01...), versionCode, author
│   ├── customize.sh                # install: guards, seed config, set permissions
│   ├── service.sh                  # boot hook: waits for boot, starts the scheduler
│   ├── uninstall.sh                # keeps user data, removes only transient state
│   ├── sepolicy.rule               # SELinux rules (none needed yet)
│   ├── update.json                 # in-app updater manifest
│   ├── scripts/                    # shell backend (dispatcher + detached engine)
│   │   ├── common.sh               # shared backend SSOT, sourced by helper + worker
│   │   ├── helper.sh               # WebUI command dispatcher (verb -> JSON)
│   │   └── worker.sh               # detached backup/restore engine (survives UI close)
│   ├── META-INF/.../update-binary  # standard installer stub (Magisk/KernelSU/APatch)
│   ├── bin/<abi>/                  # per-ABI static binaries (tar, zstd, rclone, ...)
│   │   ├── arm64-v8a/  armeabi-v7a/  x86/  x86_64/
│   ├── etc/                        # notify.sh, curl-ca.sh, authorize-landing.html (OAuth), RECOVERY.md, vdbackup_helper.dex, companion.apk
│   └── webroot/                    # the WebUI
│       ├── index.html              # layout (tabs: Apps, Backups, Destinations, Settings)
│       ├── ns.js                   # WebUI namespace prime (loads first)
│       ├── boot.js                 # anti-FOUC theme/scale prime in <head>
│       ├── shell.js                # shared shell: theme, interface scale, accent, language label
│       ├── scripts.js              # app logic + root bridge (execCommand/helper)
│       ├── i18n.js                 # translation engine (I18N.t / apply / init / set)
│       ├── cs-dropdown.js          # themed custom dropdowns (shared component)
│       ├── cs-dropdown.css         # themed custom dropdowns, styles
│       ├── vdlu.js                 # VDLiveUpdate WebUI panel (incremental self-update)
│       ├── vdlu.css                # VDLiveUpdate panel styles
│       ├── vdlu-i18n/              # VDLiveUpdate panel translations, per language
│       ├── theme.css               # shared theme tokens + 3-state (light / dark / auto) + scale
│       ├── fonts.css               # self-hosted Poppins + Roboto Mono @font-face
│       ├── styles.css              # VDBackup-specific styles (palette + body base from theme.css)
│       ├── config.json             # WebUI manifest (title, icon, strict CSP, no network)
│       ├── assets/                 # logo-icon.svg, logo-wordmark.svg
│       ├── fonts/                  # Poppins + Roboto Mono woff2
│       └── lang/                   # en.js (fallback) + en.json + 21 more <code>.json
├── README.md + README.<code>.md    # English + the 21 standard languages
├── CHANGELOG.md                    # English only
├── CONTRIBUTING.md                 # how to contribute
├── CODE_OF_CONDUCT.md              # contributor code of conduct
├── SECURITY.md                     # security policy + how to report
├── LICENSE                         # GNU AGPL-3.0-or-later
├── docs/                           # all public docs (expanded below)
├── tools/screenshots/              # dev harness: renders the WebUI -> docs/screenshots (not shipped)
└── .github/
    ├── workflows/ci.yml            # build/sanity on every push & PR
    ├── workflows/VD-Backup.yml     # manual release (workflow_dispatch)
    ├── workflows/refresh-release-notes.yml  # re-publish a release's notes (bot, no rebuild)
    ├── scripts/version.sh          # version bump (v1.0 -> v1.01 ...) + update.json
    ├── scripts/build_bin.sh        # build the per-ABI static binaries
    ├── scripts/release-notes-body.sh  # release body: changelog + @Priv8_VD banner
    ├── ISSUE_TEMPLATE/             # bug / feature templates
    └── PULL_REQUEST_TEMPLATE.md
```

## Par où commencer

- **WebUI/UX ou traductions :** `module/webroot/` (et `lang/`).
- **Logique de backup/restore :** `module/scripts/helper.sh` et `module/scripts/worker.sh`.
- **Packaging/CI :** `.github/`.

## Documentation (docs/)

```
docs/                               # all public documentation
├── USER-GUIDE.md                   # end-user guide
├── ARCHITECTURE.md                 # how VDBackup works internally
├── FILE-STRUCTURE.md               # this file
├── BINARIES.md                     # bundled binaries: origin, version, sha256
├── AI-AGENTS.md                    # notes for AI agents working on the repo
├── <code>/                         # 21 translations (ar cs de es fa fr hi id it ja ko nl pl pt ru sv th tr uk vi zh)
│   ├── USER-GUIDE.md  ARCHITECTURE.md  FILE-STRUCTURE.md  BINARIES.md  AI-AGENTS.md
│   ├── SECURITY.md  CODE_OF_CONDUCT.md  CONTRIBUTING.md
│   └── RECOVERY.md  bug_report.md  feature_request.md  PULL_REQUEST_TEMPLATE.md
└── screenshots/<code>/             # generated WebUI screenshots, per language
```

<!-- doc-footer -->

---

> _Cette documentation a été générée avec Claude (Anthropic) et est maintenue par VD171. Les corrections et améliorations sont les bienvenues, voir [CONTRIBUTING.md](fr-CONTRIBUTING)._
