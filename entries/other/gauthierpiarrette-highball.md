---
name: "Highball"
genre: "other"
url: "https://github.com/gauthierpiarrette/highball"
flags: ["unverified"]
risk_notes: "投稿ではCounter-Strike 2を含む4タイトルをverifiedとしているが、提供されたREADMEではCounter-Strike 2の個別判定を確認できない。投稿の記載とREADMEで確認できた範囲を区別して扱う。"
repo: "gauthierpiarrette/highball"
stars: 2558
forks: 119
open_issues: 132
size_kb: 23854
language: "Swift"
created: "2026-08-23"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2123737981676605762"]
fetched_at: "2026-12-25T19:45:56.735001+00:00"
---

# Highball

## 出来ること

- Apple Silicon搭載MacでWindowsゲームを動かすため、Wineやグラフィックスエンジンをセットアップし、SteamやEpicのライブラリを扱うmacOSアプリとCLI。公開互換性データベースにはゲームごとの判定や推奨レンダラーが掲載され、READMEでは検証済み実行、コミュニティ報告、機械生成予測を区別すると説明している。

## 目的・背景

- READMEによると、特定のWineビルドに固定されない構成と、出典情報を伴う再利用可能な互換性データを提供することを目指す。

## 依存関係

- README記載の実行環境はApple SiliconとmacOS 14以降。初回セットアップ時に必要に応じてRosettaを導入する。エンジンとしてWine、DXMT、D3DMetal、DXVKを扱う。

## 実行条件

- READMEではmacOS 14以降のApple Siliconが必要とされる。GUI版はDMGをApplicationsへ移して起動し、Get startedからセットアップする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewの場合は `brew install --cask highball`。CLIをソースからビルドする手順として、公式READMEはHighballとhighball-dbをcloneし、リポジトリ直下で `swift build -c release` を実行する例を掲載している。

## 変更履歴

- 2026-12-25: 初回登録
