**Languages:** [English](RECOVERY) | [العربية](ar-RECOVERY) | [Čeština](cs-RECOVERY) | [Deutsch](de-RECOVERY) | [Español](es-RECOVERY) | [فارسی](fa-RECOVERY) | Français | [हिन्दी](hi-RECOVERY) | [Bahasa Indonesia](id-RECOVERY) | [Italiano](it-RECOVERY) | [日本語](ja-RECOVERY) | [한국어](ko-RECOVERY) | [Nederlands](nl-RECOVERY) | [Polski](pl-RECOVERY) | [Português](pt-RECOVERY) | [Русский](ru-RECOVERY) | [Svenska](sv-RECOVERY) | [ไทย](th-RECOVERY) | [Türkçe](tr-RECOVERY) | [Українська](uk-RECOVERY) | [Tiếng Việt](vi-RECOVERY) | [中文](zh-RECOVERY)

---

# VDBackup, récupérer un backup sur un PC (Windows / macOS / Linux)

Vos backups VDBackup utilisent des **formats standard**, donc vous pouvez les ouvrir n'importe où,
sans ce module. Un dossier de backup contient un `manifest.json`, les APK
(`*.apk.zst`) et les archives de données (`<item>.tar.zst`, `.tar.gz` ou `.tar.lz4`),
éventuellement chiffrées avec un `.age` en suffixe.

## Outils dont vous pourriez avoir besoin

- **zstd** : https://github.com/facebook/zstd/releases  (macOS : `brew install zstd` ; Linux : `apt install zstd`)
- **age** (seulement pour les fichiers `.age`) : https://github.com/FiloSottile/age/releases
- `tar` est intégré à macOS, Linux et Windows 10/11 modernes.
- `gzip` est intégré partout ; pour `.tar.gz` vous n'avez besoin de rien de plus.

## 1. Déchiffrer (seulement si le fichier se termine par `.age`)

Fichier de clé (recommandé) :

```
age -d -i age.key -o data.tar.zst  data.tar.zst.age
```

Phrase de passe :

```
age -d -o data.tar.zst  data.tar.zst.age      # age will prompt for the passphrase
```

Faites de même pour chaque fichier `*.age` (APK et archives de données).

## 2. Décompresser + extraire

`.tar.zst` :

```
zstd -d data.tar.zst            # -> data.tar
tar  -xf data.tar               # extracts the files
```

`.tar.gz` :

```
tar -xzf data.tar.gz
```

`.tar.lz4` (zstd lit le lz4) :

```
zstd -d --format=lz4 data.tar.lz4 -o data.tar
tar  -xf data.tar
```

Les APK ne sont que des fichiers APK (ZIP) compressés en zstd :

```
zstd -d base.apk.zst            # -> base.apk  (a normal installable APK)
```

## Notes

- Les fichiers extraits conservent leurs chemins relatifs ; le contexte SELinux, uid/gid et modes
  sont à l'intérieur du tar (et ne sont réappliqués correctement que lorsque vous restaurez sur Android).
- `manifest.json` décrit exactement ce qu'est chaque fichier, la version de l'application et
  l'owner/contexte d'origine. C'est la source de vérité.
- Rien ici n'est lié à un appareil spécifique : la même phrase de passe/fichier de clé fonctionne sur n'importe quelle
  machine.

<!-- doc-footer -->

---

> _Cette documentation a été générée avec Claude (Anthropic) et est maintenue par VD171. Les corrections et améliorations sont les bienvenues ; voir [CONTRIBUTING.md](fr-CONTRIBUTING)._
