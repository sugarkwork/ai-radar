---
name: "Google Workspace MCP Server"
genre: "mcp-server"
url: "https://github.com/aaronsb/google-workspace-mcp"
repo: "aaronsb/google-workspace-mcp"
license: "Apache-2.0"
stars: 225
language: "TypeScript"
created: "2025-01-27"
updated: "2026-12-11"
forks: 66
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3155
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/zhouuohzz/status/2131262200891269144"]
fetched_at: "2026-12-27T21:11:38.979550+00:00"
---

# Google Workspace MCP Server

## 出来ること

- READMEでは、Gmail、Calendar、Drive、Docs、Sheets、Tasks、Meet、Contactsを含むGoogle Workspace各サービスをMCP経由で操作する機能を説明しています。メールやカレンダーの操作、Driveの検索・入出力、Docs・Sheetsの編集、複数アカウント管理、複数操作の連鎖実行などが記載されています。

## 目的・背景

- AIエージェントからGoogle Workspaceへアクセスし、会話中の依頼に応じてGoogle APIを呼び出すためのMCPサーバーとして紹介されています。

## 依存関係

- 導入前にGoogle OAuth 2.0 Desktop appの認証情報を作成し、利用するGoogle APIを有効化する手順がREADMEにあります。Claude Codeおよびnpm経由の導入ではNode.js 22.12以上が必要と記載されています。

## 実行条件

- Google OAuth Client IDとClient Secretが必要です。READMEにはClaude Desktop用.mcpb、Claude Code用コマンド、その他のMCPクライアント向け設定例が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code例では、Google OAuth認証情報を環境変数に渡し、`claude mcp add google-workspace -e GOOGLE_CLIENT_ID=... -e GOOGLE_CLIENT_SECRET=... -- npx -y @aaronsb/google-workspace-mcp`を実行します。

## 変更履歴

- 2026-12-27: 初回登録
