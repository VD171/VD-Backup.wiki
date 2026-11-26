**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | [Français](fr-RECOVERY) | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | Українська | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

---

# VDBackup: відновлення резервної копії на ПК (Windows / macOS / Linux)

Ваші резервні копії VDBackup використовують **стандартні формати**, тож ви можете відкрити їх будь-де,
без цього модуля. Тека резервної копії містить `manifest.json`, APK
(`*.apk.zst`) та архіви даних (`<item>.tar.zst`, `.tar.gz` або `.tar.lz4`),
за бажанням зашифровані кінцевим `.age`.

## Інструменти, які можуть знадобитися

- **zstd**: https://github.com/facebook/zstd/releases  (macOS: `brew install zstd`, Linux: `apt install zstd`)
- **age** (лише для файлів `.age`): https://github.com/FiloSottile/age/releases
- `tar` вбудовано в macOS, Linux і сучасні Windows 10/11.
- `gzip` вбудовано скрізь, для `.tar.gz` вам не потрібно нічого додаткового.

## 1. Розшифрування (лише якщо файл закінчується на `.age`)

Файл ключа (рекомендовано):

```
age -d -i age.key -o data.tar.zst  data.tar.zst.age
```

Парольна фраза:

```
age -d -o data.tar.zst  data.tar.zst.age      # age запитає парольну фразу
```

Зробіть те саме для кожного файлу `*.age` (APK та архівів даних).

## 2. Розпакування + видобування

`.tar.zst`:

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # видобуває файли
```

`.tar.gz`:

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd читає lz4):

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

APK: це просто стиснені zstd файли APK (ZIP):

```
zstd -d base.apk.zst            # -> base.apk  (звичайний встановлюваний APK)
```

## Нотатки

- Видобуті файли зберігають свої відносні шляхи, контекст SELinux, uid/gid та режими
  містяться всередині tar (і правильно застосовуються лише коли ви відновлюєте на Android).
- `manifest.json` описує точно, чим є кожен файл, версію застосунку та
  початкового власника/контекст. Це джерело істини.
- Ніщо тут не прив'язане до конкретного пристрою: та сама парольна фраза/файл ключа працює на будь-якій
  машині.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
