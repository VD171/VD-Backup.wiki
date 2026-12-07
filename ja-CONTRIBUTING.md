**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | 日本語 | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ja-CONTRIBUTING) · [العربية](ja-CONTRIBUTING) · [Čeština](ja-CONTRIBUTING) · [Deutsch](ja-CONTRIBUTING) · [Español](ja-CONTRIBUTING) · [فارسی](ja-CONTRIBUTING) · [Français](ja-CONTRIBUTING) · [हिन्दी](ja-CONTRIBUTING) · [Bahasa Indonesia](ja-CONTRIBUTING) · [Italiano](ja-CONTRIBUTING) · 日本語 · [한국어](ja-CONTRIBUTING) · [Nederlands](ja-CONTRIBUTING) · [Polski](ja-CONTRIBUTING) · [Português](ja-CONTRIBUTING) · [Русский](ja-CONTRIBUTING) · [Svenska](ja-CONTRIBUTING) · [ไทย](ja-CONTRIBUTING) · [Türkçe](ja-CONTRIBUTING) · [Українська](ja-CONTRIBUTING) · [Tiếng Việt](ja-CONTRIBUTING) · [中文](ja-CONTRIBUTING)

---

# VDBackup へのコントリビュート

ご協力ありがとうございます！ VDBackup は貢献しやすいことを目指しています。このガイドでは、
各要素がどこにあるか、そして私たちが従っている数少ない慣習を説明します。

## プロジェクトの概要

VDBackup は **KernelSU/APatch/Magisk WebUI モジュール** です。シェルスクリプト + バニラ JS の
WebUI + ABI ごとの静的バイナリで構成されます。コア機能にアプリは不要です。
[ARCHITECTURE.md](ja-ARCHITECTURE) と [docs/FILE-STRUCTURE.md](ja-FILE-STRUCTURE) を参照してください。

これは、オープンでルートネイティブな **Swift Backup、Neo-Backup、Android-DataBackup の後継** です。
それらの機能を AGPLv3 のもとに統合し、既存の Neo-Backup および Android-DataBackup バックアップの
インポートに対応することで、移行を可能にします。

## AI コントリビューター歓迎

AI アシスタントやエージェントは、ここでは後付けではなく一級のコントリビューターです。

- このプロジェクトは機械可読であるように作られています。すべての `helper.sh` の verb は単一の
  JSON オブジェクトを出力し、エンジンは素の POSIX シェルで、ファイル配置は
  [docs/FILE-STRUCTURE.md](ja-FILE-STRUCTURE) に文書化されています。
- エージェントは、その JSON API を通じてモジュールの **すべて** のコンテンツとアクションを
  ヘッドレスで管理できます。完全な制御面、verb、安全ガードは
  [docs/AI-AGENTS.md](ja-AI-AGENTS) にあります。
- AI 支援によるパッチは、他のあらゆるパッチと同じ基準でレビュー・受理されます。すなわち、
  誰が（あるいは何が）書いたかではなく、正確さ、明快さ、そして以下の慣習によって判断されます。
- エージェントから VDBackup を操作する場合は、`helper.sh` の JSON 出力を
  契約として使用してください。WebUI をスクレイピングしないでください。
- 全員に同じ基準です。実際の機能が弱められることは決してなく、シークレットやデバイスデータが
  リポジトリに入ることは決してなく（厳格な [.gitignore](https://github.com/VD171/VD-Backup/blob/main/.gitignore) を参照）、変更を伴う
  アクションは確認と監査を伴い続けます。

## 開発環境のセットアップ

- テストにはルート化されたデバイス/エミュレータ（KernelSU、APatch、Magisk）が必要です。
- フラッシュ可能な zip をビルド：`cd module && zip -r9 ../VD-Backup-dev.zip .` してからフラッシュします。
- WebUI は `module/webroot/`（ルートマネージャから開きます）です。バックエンドは
  `module/helper.sh`（ディスパッチャ）と `module/worker.sh`（デタッチエンジン）です。
- ネイティブバイナリは `module/bin/<abi>/` にあり、CI
  （`.github/scripts/build_bin.sh`）によって生成されます。通常は手動で再ビルドしません。

## 慣習

- **すべてのソースファイル**（`.sh`、`.js`、`.css`、`.html`、`.svg`、`.yml`）は、
  プロジェクトのバナーヘッダ（既存のファイルからコピー）で始まります。例外はありません。
- **コードとコメントは英語で。** コメントは最小限に、必要な箇所だけにします。
- **em-dash も en-dash も使わない**。常に素のハイフン `-` を使います。
- WebUI は **バニラ JS**（単一の `scripts.js`）です。フレームワークなし。ルートとの通信は
  `helper(verb, args)` ラッパーのみを通じて行い、補間するすべての値をエスケープします。
- 実際の機能（SELinux/uid/gid/モードの保持など）を **決して弱めない** でください。
- 変更を伴うアクション（リストア、削除）は確認を求め、監査ログを書き込む必要があります。

## 国際化（i18n）

- UI 文字列は `module/webroot/lang/` にあります。英語が正式なフォールバックです
  （`en.js` + `en.json`）。他の 20 言語は `<code>.json` です。
- 文字列を追加・変更するには：`en.js` **と** `en.json` を編集し、その後すべての
  `<code>.json` を更新します。表示ラベルに手を入れることは、**すべての** 言語ファイルと
  **すべての** `README.<code>.md` を更新することを意味します。
- 翻訳は素の JSON です。初めての貢献に最適です。言語一覧は
  `module/webroot/i18n.js` を参照してください。

## コミットと PR

- PR は焦点を絞ってください。何を、なぜ変更したかを記述します。
- コミットをサインオフ（DCO）：`git commit -s`（`Signed-off-by:` を追加します）。
- CI はグリーンを保つ必要があります。レビューでは親切に。[CODE_OF_CONDUCT.md](ja-CODE_OF_CONDUCT) を参照してください。

## 初心者向けの課題（Good first issues）

`good first issue` と `help wanted` のラベルを探してください。翻訳、ドキュメント、新しい
`rclone` 宛先プリセット、WebUI の仕上げは、どれも素晴らしい出発点です。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
