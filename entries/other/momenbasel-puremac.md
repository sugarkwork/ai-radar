---
name: "PureMac"
genre: "other"
url: "https://github.com/momenbasel/PureMac"
repo: "momenbasel/PureMac"
stars: 8767
forks: 503
open_issues: 8
size_kb: 26392
language: "Swift"
created: "2026-04-08"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135748262011224478"]
fetched_at: "2026-12-24T03:54:08.430556+00:00"
---

# PureMac

## 出来ること

- READMEによると、macOS上でストレージの確認、キャッシュ等のクリーンアップ、アプリのアンインストール、関連ファイルの検索、重複ファイルやローカルスナップショットの管理などを行う。アプリ関連ファイルの検出はヒューリスティックで、削除対象のパスを確認してから操作する。削除方法は機能により異なり、Trashへ移動する操作と完全削除する操作がある。

## 目的・背景

- 作者は、ストレージ使用量を確認・整理できる無料のオープンソースMacアプリとして紹介している。READMEでは、不要な不安をあおる表示や、RAM高速化・purgeable領域回収の過剰な主張を避ける方針も述べている。これらはREADME上の作者の説明。

## 依存関係

- 通常のインストールはHomebrew caskまたは署名・公証済みDMGから行う手順。ソースからビルドする場合、README記載の手順ではHomebrewでXcodeGenを導入し、Xcodeのxcodebuildを使う。

## 実行条件

- READMEにはmacOS 13.0以降と記載。ソースビルド手順ではXcodeGenとXcodeのxcodebuildを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install --cask puremac` を実行するか、GitHub ReleasesからDMGを取得してPureMacを `/Applications` にドラッグする。CLIは `brew install momenbasel/tap/puremac-cli` の後に `puremac` で起動する。

## 変更履歴

- 2026-12-24: 初回登録
