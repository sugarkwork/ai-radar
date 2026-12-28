---
name: "EasyRPG Player"
genre: "other"
url: "https://github.com/EasyRPG/Player"
repo: "EasyRPG/Player"
license: "GPL-3.0"
stars: 1286
language: "C++"
created: "2012-01-29"
updated: "2026-12-23"
forks: 277
open_issues: 459
commits_30d: 73
commit_cadence: "daily"
commits_90d: 100
size_kb: 43964
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125341186445681039"]
fetched_at: "2026-12-28T06:34:07.025915+00:00"
---

# EasyRPG Player

## 出来ること

- RPGツクール2000/2003およびEasyRPGのゲームを実行するゲームインタプリタです。liblcfを使ってRPGツクールのゲームデータを読み込みます。

## 目的・背景

- EasyRPG Projectの一部として開発されている、RPGツクール2000/2003のゲームをプレイするためのインタプリタです。

## 依存関係

- 必須: liblcf、SDL3またはSDL2 2.0.14以降、Pixman、libpng、zlib、fmtlib 6以降。外部フォントとUnicodeテキスト整形にはFreeType2とHarfBuzz、音声形式の追加対応などには各種推奨ライブラリが挙げられています。機能の利用可否はビルド構成に依存します。

## 実行条件

- 実行ファイル `easyrpg-player` を、`RPG_RT.exe` があるRPGツクール2000/2003のゲームプロジェクトフォルダから起動します。SDL 1.2も引き続き対応していますが非推奨です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. EasyRPG Playerを用意します。READMEには各種プラットフォーム向け日次ビルドとリリース版の配布先が記載されています。2. `RPG_RT.exe` と同じ場所にあるゲームプロジェクトフォルダから `easyrpg-player` を実行します。

## 変更履歴

- 2026-12-28: 初回登録
