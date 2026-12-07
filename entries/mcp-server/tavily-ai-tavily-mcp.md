---
name: "Tavily MCP Server"
genre: "mcp-server"
url: "https://github.com/tavily-ai/tavily-mcp"
repo: "tavily-ai/tavily-mcp"
license: "MIT"
language: "TypeScript"
created: "2025-01-27"
updated: "2026-11-18"
forks: 319
open_issues: 64
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 37
size_kb: 58150
archived: false
flags: ["unverified"]
risk_notes: "README記載の接続手順・機能説明は独立検証していない。APIキー認証またはOAuth認証が必要で、APIキーの取得条件や料金・利用上限はこのREADMEでは確認できない。"
stars: 2513
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/tingshuonilaig2/status/2129956674010255843"]
fetched_at: "2026-12-07T15:35:36.869962+00:00"
---

# Tavily MCP Server

## 出来ること

- 公式READMEは、Tavily MCP Serverが検索、ウェブページからの情報抽出、ウェブサイトの構造化マップ作成、サイトのクロール用ツールを提供すると説明している。検索ツールはリアルタイムのウェブ検索に対応すると記載されている。

## 目的・背景

- 投稿者は、ウェブにアクセスできないエージェントは推測に頼り続けると述べ、Tavily MCPで新しいウェブ情報を取得する用途を紹介している。機能説明は投稿者の主張であり、独立した効果測定ではない。

## 依存関係

- ローカル実行の前提条件として、Tavily APIキー、Node.js v20以上、およびClaude DesktopまたはCursorをREADMEは挙げている。GitはGit経由のインストール方法を使う場合のみ必要とされる。

## 実行条件

- READMEにはローカル実行例として `npx -y tavily-mcp@latest` が示されている。Claude Codeでは `claude mcp add --transport http tavily https://mcp.tavily.com/mcp` によるOAuth接続手順があり、APIキーをURLに含める方法も記載されている。Cursor向けにはMCP設定へのサーバー追加と認証設定が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのClaude Code向けOAuth例では、`claude mcp add --transport http tavily https://mcp.tavily.com/mcp` を実行し、Claude Codeを起動して `/mcp` を開き、Tavilyサーバーを選択して認証を完了する。READMEは、接続後に検索・抽出・マップ・クロールの各ツールを利用できるとしている。

## 変更履歴

- 2026-12-07: 初回登録
