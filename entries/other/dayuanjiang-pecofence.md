---
name: "PecoFence"
genre: "other"
url: "https://github.com/DayuanJiang/PecoFence"
flags: ["unverified"]
risk_notes: "機能と効果は作者のREADMEに基づく。外部AIエージェント側の導入条件は添付READMEでは確認できない。"
repo: "DayuanJiang/PecoFence"
stars: 1665
forks: 113
open_issues: 48
size_kb: 71388
language: "Rust"
created: "2026-09-13"
updated: "2026-12-09"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/fhwofjow51260/status/2134624883690844637"]
fetched_at: "2026-12-20T23:54:14.055059+00:00"
---

# PecoFence

## 出来ること

- デスクトップのファイルを半透明のパネルに整理し、タブで切り替えられる。拡張子などによる自動分類、レイアウトのスナップショット、設定のエクスポート・インポートに対応すると作者は説明している。付属CLIを介してClaude Code、Codex、Cursorから設定を操作できるという。

## 目的・背景

- Windows 11・10向けの無料オープンソースのStardock Fences代替。ファイル整理と配置の保存、AIエージェントによる設定変更を目的とする。

## 依存関係

- CLIは同梱。AI連携には対応するコーディングエージェントを使用する。PC全体の検索にはEverything連携を設定する。その他の依存関係は添付READMEでは不明。

## 実行条件

- Windows 11・10。Microsoft Store版ではCLIがPATHに追加される。ポータブルZIP版ではpecofence-cli.exeのパスを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PecoFenceを開き、CLIで現在の設定を確認してから変更前の設定を保存する。READMEの例では以下の順に実行する。
```powershell
pecofence-cli describe
pecofence-cli config export "$env:USERPROFILE\pecofence-before-ai.json"
pecofence-cli snapshot save before-cleanup
pecofence-cli fence create --title Docs
pecofence-cli rule add --name PDFs --ext pdf --to Docs --index 0
pecofence-cli rule apply
pecofence-cli settings set theme dark
pecofence-cli fence set --all opacity clear
```

## 変更履歴

- 2026-12-21: 初回登録
