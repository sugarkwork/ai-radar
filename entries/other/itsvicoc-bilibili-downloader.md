---
name: "BiliFlow（bilibili-downloader）"
genre: "other"
url: "https://github.com/itsVicOC/bilibili-downloader"
repo: "itsVicOC/bilibili-downloader"
license: "MIT"
stars: 319
language: "Python"
created: "2026-05-16"
updated: "2026-12-22"
forks: 30
open_issues: 12
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 100
size_kb: 726236
archived: false
flags: ["unverified"]
risk_notes: "READMEは「有権利保存できるコンテンツ」の整理を用途として掲げ、会員・有料・地域・DRM・アカウント権限の回避をしないと説明している。利用時は保存・利用権限を確認すること。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124559283497193551"]
fetched_at: "2026-12-27T03:53:09.772788+00:00"
---

# BiliFlow（bilibili-downloader）

## 出来ること

- Bilibiliの動画・多P・番組・合集・シリーズ・收藏夹の解析とダウンロード、ライブ録画、ローカル整理に使えるGUI・CLIツール。動画や音声とともに字幕、弾幕、カバー画像、メタデータを保存できる。READMEには一時停止後の再開、1～8並列、ライブの開播監視・再接続・録画の結合出力も記載されている。

## 目的・背景

- 動画ダウンロード、ライブ録画、ローカルアーカイブをひとつのデスクトップ作業環境にまとめるプロジェクト。READMEでは、利用者が保存する権利を持つ影音コンテンツの整理を目的として説明している。

## 依存関係

- full版にはFFmpegとライブ録画エンジンが含まれる。lite版ではFFmpegを別途用意し、ライブ録画時は録画エンジンも設定する。ソース実行ではFFmpegの用意が必要。

## 実行条件

- Windows 10/11（x64）、macOS 13以降（Apple Silicon）向けの配布パッケージがREADMEに記載されている。Linuxはソースから実行。READMEのビルド案内にはPython 3.11～3.12とある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版を起動し、BV/AV/ep番号または動画URLを貼り付けて解析。分P、画質、出力形式、字幕・弾幕・カバー等を選び、キューに追加する。合集や收藏夹は一括インポートで内容をプレビューしてから対象を選択する。ライブ録画はライブ録画画面で部屋番号またはURLを追加し、監視を有効にする。

## 変更履歴

- 2026-12-27: 初回登録
