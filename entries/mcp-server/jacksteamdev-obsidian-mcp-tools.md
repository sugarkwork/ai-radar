---
name: "MCP Tools for Obsidian"
genre: "mcp-server"
url: "https://github.com/jacksteamdev/obsidian-mcp-tools"
repo: "jacksteamdev/obsidian-mcp-tools"
license: "MIT"
stars: 829
language: "TypeScript"
created: "2024-12-28"
updated: "2026-05-13"
forks: 119
open_issues: 56
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20091
archived: true
flags: ["unverified"]
risk_notes: "アーカイブ済みです。READMEが具体的に案内するクライアントはClaude Desktopです。CodexやChatGPT Desktopとの接続手順・対応はREADMEで確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ugurunsoz/status/2130814756080488941"]
fetched_at: "2026-12-28T08:34:52.183094+00:00"
---

# MCP Tools for Obsidian

## 出来ること

- Obsidianのvaultにあるノートの参照、意味や文脈に基づく検索、Obsidianテンプレートの実行を、MCP対応クライアントから利用するためのプラグインとローカルMCPサーバーです。READMEに記載された機能説明であり、独立した動作検証はしていません。

## 目的・背景

- ObsidianのノートをAIアプリから利用できるようにすることを目的としています。READMEによると、プラグインがvaultへのMCP機能を追加し、ローカルMCPサーバーがAIアプリとの通信を仲介します。作者はプロジェクトをアーカイブしたと説明しています。

## 依存関係

- README記載の必須条件はObsidian v1.7.7以上、設定済みのClaude Desktop、APIキーを設定したLocal REST APIプラグインです。テンプレート機能の拡張にはTemplater、意味検索にはSmart Connectionsが推奨されています。

## 実行条件

- プラグイン設定からサーバーをインストールすると、対応プラットフォーム用のサーバーバイナリを取得し、Claude Desktopの設定を行う手順です。インストールと設定変更には利用者の許可が必要とREADMEにあります。README記載の要件・手順であり、現在の環境での実行可否は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Obsidian Community Pluginsからプラグインをインストールして有効化する。2. プラグイン設定を開き、「Install Server」を押す。READMEによると、これによりサーバーの取得とClaude Desktopの設定が行われます。実際の動作は未検証です。

## 変更履歴

- 2026-12-28: 初回登録
