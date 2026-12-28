---
name: "Power Platform Skills"
genre: "coding-agent"
url: "https://github.com/microsoft/power-platform-skills"
repo: "microsoft/power-platform-skills"
license: "MIT"
stars: 1267
language: "JavaScript"
created: "2026-01-21"
updated: "2026-12-28"
forks: 257
open_issues: 222
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 100
size_kb: 131106
archived: false
flags: ["unverified"]
risk_notes: "利用には対応するAIアシスタントとPower Platform環境が必要。Node.jsもクイックインストーラーと多くのプラグインで必要とREADMEにある。環境の権限や追加ツールの要件はプラグインごとに異なる。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125292113600598178"]
fetched_at: "2026-12-28T05:30:34.562978+00:00"
---

# Power Platform Skills

## 出来ること

- 自然言語でPower Platform開発の依頼を行い、AIアシスタントが質問、計画提示、確認を経て、テーブル作成から環境への公開までの作業を支援する。READMEにはPower Pages、モデル駆動型アプリ、Canvas apps、コードアプリ（preview）、モバイルアプリ（private preview）、Power Automate、Dataverse、Process Intelligence、PCF、MCP Appsなどが挙げられている。

## 目的・背景

- GitHub CopilotやClaude CodeなどのAIアシスタントに、Power Platform上で作業するためのプラグインを提供する。

## 依存関係

- AIアシスタントとPower Platform環境が必要。Node.jsはクイックインストーラーと多くのプラグインで必要。プラグインによってAzure CLIや.NET SDKなど追加ツールが必要な場合がある。

## 実行条件

- Power Platform環境内のリソースを作成・変更する権限が必要。READMEはGitHub Copilotアプリ、GitHub Copilot CLI、Claude Codeを利用先として案内し、要件はプラグインごとに確認するよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のクイックインストールでは、macOS/Linux/Windows（cmd）で `curl -fsSL https://raw.githubusercontent.com/microsoft/power-platform-skills/main/scripts/install.js | node` を実行する。Windows PowerShell向けのコマンドも掲載されている。インストーラーはPower Platform CLI（pac）が未導入なら導入し、Claude CodeとGitHub Copilot CLIを検出してプラグインをインストールする。コマンドは実行していない。

## 変更履歴

- 2026-12-28: 初回登録
