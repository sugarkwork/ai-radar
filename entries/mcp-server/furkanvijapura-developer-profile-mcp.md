---
name: "Developer Profile MCP server"
genre: "mcp-server"
url: "https://github.com/furkanvijapura/developer-profile-mcp"
repo: "furkanvijapura/developer-profile-mcp"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-12-18"
updated: "2026-12-18"
forks: 1
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 105
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FurkanVijapura/status/2136752492725862532"]
fetched_at: "2026-12-26T10:06:40.083310+00:00"
---

# Developer Profile MCP server

## 出来ること

- 公開されている職務プロフィール情報を、MCPの10個の読み取り専用ツール、Markdownリソース、3つのプロンプト、5つのAgent Skills経由でAIアシスタントに提供する。READMEにはプロフィール、経験、学歴・資格、スキル、モバイル・AIの専門性、プロジェクト、サービス、連絡先情報が対象として挙げられている。

## 目的・背景

- 作者のポートフォリオに掲載された公開職務情報をAIアシスタントが参照できるようにするサーバー。READMEによると、スキルの習熟度区分を保持し、親しみのある技術を本番経験として誤って提示しないようにしている。

## 依存関係

- 公式TypeScript SDK（`@modelcontextprotocol/server` v2）を使用。READMEはNode.js 22.19以降を実行条件としている。

## 実行条件

- Node.js 22.19以降。ローカルでは`npm install`後に`npm run dev`で起動できる。Cloudflareアカウントへのデプロイ手順もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claudeから接続する場合は、README記載のコマンドを実行する：`claude mcp add --transport http furkan-vijapura https://furkan-vijapura-mcp.furkanvijapura.workers.dev/mcp`。他のクライアント向け設定はREADME記載の作者サイトを参照。

## 変更履歴

- 2026-12-26: 初回登録
