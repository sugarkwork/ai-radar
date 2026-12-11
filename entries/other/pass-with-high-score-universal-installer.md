---
name: "Universal Installer"
genre: "other"
url: "https://github.com/pass-with-high-score/universal-installer"
repo: "pass-with-high-score/universal-installer"
license: "GPL-3.0"
stars: 1952
language: "Kotlin"
created: "2025-07-28"
updated: "2026-12-10"
forks: 105
open_issues: 31
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 29422
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/bkdgiffug/status/2121236640140042480"]
fetched_at: "2026-12-11T13:24:50.968090+00:00"
---

# Universal Installer

## 出来ること

- 公式READMEによると、APK・分割APK（.apks、.xapk、.apkm、.apk+）を扱い、複数の個別APKを一つのインストールセッションにまとめられる。Phone/Tablet、Android TV、Wear OS向けのアプリがある。インストール方式は標準システムインストーラー、Shizuku、Root（libsu）で、Phone/TabletではPorterをShizukuエンジンとして使えると説明されている。

## 目的・背景

- READMEは、一般的なAPKに加えて分割パッケージやOBBを扱うAndroid向けのパッケージ管理・サイドロードツールとして説明している。投稿者も複雑な形式のAPKをインストールする用途を紹介している。各機能の実機での動作はこの確認では独立検証していない。

## 依存関係

- README記載の技術スタックは、インストーラーエンジンのAckpineとShizuku（またはShizuku APIブリッジ経由のPorter）、通信のKtor、保存・非同期処理のRoom、DataStore、WorkManager、依存性注入のKoin。

## 実行条件

- READMEのソースビルド要件はAndroid Studio Ladybug以降、JDK 17以降、Android SDK 36。Phone/Tabletのopensource flavorは ./gradlew :app:assembleOpensourceDebug でビルドできる。play flavorには app/src/play/google-services.json が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGoogle Play、F-Droid、IzzyOnDroid、GitHub Releasesの配布先を案内している。ソースからPhone/Tablet版をビルドする場合は、要件を用意してリポジトリのルートで ./gradlew :app:assembleOpensourceDebug を実行する。

## 変更履歴

- 2026-12-11: 初回登録
