**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | Русский | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ru-CONTRIBUTING) · [العربية](ru-CONTRIBUTING) · [Čeština](ru-CONTRIBUTING) · [Deutsch](ru-CONTRIBUTING) · [Español](ru-CONTRIBUTING) · [فارسی](ru-CONTRIBUTING) · [Français](ru-CONTRIBUTING) · [हिन्दी](ru-CONTRIBUTING) · [Bahasa Indonesia](ru-CONTRIBUTING) · [Italiano](ru-CONTRIBUTING) · [日本語](ru-CONTRIBUTING) · [한국어](ru-CONTRIBUTING) · [Nederlands](ru-CONTRIBUTING) · [Polski](ru-CONTRIBUTING) · [Português](ru-CONTRIBUTING) · Русский · [Svenska](ru-CONTRIBUTING) · [ไทย](ru-CONTRIBUTING) · [Türkçe](ru-CONTRIBUTING) · [Українська](ru-CONTRIBUTING) · [Tiếng Việt](ru-CONTRIBUTING) · [中文](ru-CONTRIBUTING)

---

# Вклад в VDBackup

Спасибо за помощь! VDBackup задуман так, чтобы в него было легко вносить вклад. Это руководство
подскажет, где что находится, и немногочисленные соглашения, которых мы придерживаемся.

## Проект с высоты птичьего полёта

VDBackup, это **WebUI-модуль KernelSU/APatch/Magisk**: shell-скрипты + WebUI на vanilla-JS
+ статические бинарники для каждого ABI. Для основных функций приложение не требуется. См.
[ARCHITECTURE.md](ru-ARCHITECTURE) и [docs/FILE-STRUCTURE.md](ru-FILE-STRUCTURE).

Это открытый, root-нативный **преемник Swift Backup, Neo-Backup и
Android-DataBackup**: объединение их функций под AGPLv3, с импортом существующих
резервных копий Neo-Backup и Android-DataBackup, чтобы люди могли мигрировать.

## Участники-ИИ приветствуются

ИИ-ассистенты и агенты здесь полноправные участники, а не что-то второстепенное.

- Проект создан машиночитаемым: каждый глагол `helper.sh` печатает единственный
  JSON-объект, движок, это обычный POSIX shell, а раскладка файлов задокументирована в
  [docs/FILE-STRUCTURE.md](ru-FILE-STRUCTURE).
- Агент может администрировать **любой** контент и действие модуля headless через
  этот JSON API, вся поверхность управления, глаголы и предохранители описаны в
  [docs/AI-AGENTS.md](ru-AI-AGENTS).
- Патчи, созданные с помощью ИИ, рассматриваются и принимаются на тех же условиях, что и любые другие, по
  корректности, ясности и соглашениям ниже, а не по тому, кто (или что) их написал.
- Если вы управляете VDBackup из агента, используйте JSON-вывод `helper.sh` как
  контракт, не парсите WebUI.
- Планка одинакова для всех: реальные функции никогда не ослабляются, секреты и данные устройства
  никогда не попадают в репозиторий (см. строгий [.gitignore](https://github.com/VD171/VD-Backup/blob/main/.gitignore)), а изменяющие
  действия остаются подтверждёнными и запротоколированными.

## Настройка окружения разработки

- Для тестирования вам нужно устройство/эмулятор с root (KernelSU, APatch или Magisk).
- Соберите прошиваемый zip: `cd module && zip -r9 ../VD-Backup-dev.zip .`, затем прошейте его.
- WebUI находится в `module/webroot/` (откройте его из root-менеджера). Бэкенд, это
  `module/helper.sh` (диспетчер) и `module/worker.sh` (отсоединённый движок).
- Нативные бинарники находятся в `module/bin/<abi>/` и производятся CI
  (`.github/scripts/build_bin.sh`), обычно вы не пересобираете их вручную.

## Соглашения

- **Каждый исходный файл** (`.sh`, `.js`, `.css`, `.html`, `.svg`, `.yml`) начинается с
  баннера-заголовка проекта (скопируйте его из любого существующего файла). Без исключений.
- **Код и комментарии на английском.** Комментарии держите минимальными и только там, где нужно.
- **Никаких em-dash или en-dash**, всегда используйте обычный дефис `-`.
- WebUI, это **vanilla JS** (один `scripts.js`), без фреймворков. Обращайтесь к root только через
  обёртку `helper(verb, args)` и экранируйте каждое интерполируемое значение.
- **Никогда не ослабляйте** реальную функцию (например, сохранение SELinux/uid/gid/режимов).
- Изменяющие действия (восстановление, удаление) должны запрашивать подтверждение и писать журнал аудита.

## Интернационализация (i18n)

- UI-строки находятся в `module/webroot/lang/`. Английский, канонический запасной вариант
  (`en.js` + `en.json`), остальные 20 языков, это `<code>.json`.
- Чтобы добавить или изменить строку: отредактируйте `en.js` **и** `en.json`, затем обновите каждый
  `<code>.json`. Правка видимой надписи означает обновление **всех** языковых файлов и
  **всех** `README.<code>.md`.
- Переводы, это обычный JSON, отличный первый вклад. См. список языков в
  `module/webroot/i18n.js`.

## Коммиты и PR

- Держите PR сфокусированными. Описывайте что и зачем.
- Подписывайте свои коммиты (DCO): `git commit -s` (добавляет `Signed-off-by:`).
- CI должен оставаться зелёным. Будьте доброжелательны в ревью, см. [CODE_OF_CONDUCT.md](ru-CODE_OF_CONDUCT).

## Хорошие первые задачи

Ищите метки `good first issue` и `help wanted`. Переводы, документация, новые
пресеты назначений `rclone` и полировка WebUI, всё это отличные отправные точки.

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VD171. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
