---
name: "Obsidian + Claude Code: AI Accountability System"
genre: "agent-framework"
url: "https://github.com/ballred/obsidian-claude-pkm"
repo: "ballred/obsidian-claude-pkm"
license: "MIT"
stars: 1912
language: "Shell"
created: "2025-08-07"
updated: "2026-02-18"
forks: 131
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 168
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:32:20.204096+00:00"
---

# Obsidian + Claude Code: AI Accountability System

## 出来ること

- READMEによると、Obsidian vault上でClaude Codeのskillsとagentsを使い、3年目標から年間・月間目標、プロジェクト、週間レビュー、日次ノートまでを連携して管理します。`/daily`、`/weekly`、`/monthly`、`/project`、`/review`などのコマンド、既存vaultへの`/adopt`、4種類の専門agent、Gitの自動commit hookが説明されています。

## 目的・背景

- 目標、プロジェクト、日次ノート、タスクを連携させ、日々の行動を目標に結び付けて確認する実行・説明責任の仕組みとして紹介されています。効果に関する記述はREADME作者の説明です。

## 依存関係

- READMEには「Zero dependencies」とあります。セットアップの前提としてObsidian、Claude Code CLI、Gitが列挙されています。

## 実行条件

- README記載の前提はObsidian、Claude Code CLI、Gitです。Windowsでは`setup.bat`を実行する手順、その他の環境向けには`setup.sh`を実行する手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、リポジトリをcloneし、Unix系では`chmod +x scripts/setup.sh && ./scripts/setup.sh`、Windowsでは`scripts\setup.bat`を実行します。vaultをObsidianで開き、vaultの場所で`claude`を起動して、初回に`/onboard`を実行します。既存vaultでは、そのvaultのルートでClaude Codeを起動し`/adopt`を実行する手順です。

## 変更履歴

- 2026-12-24: 初回登録
