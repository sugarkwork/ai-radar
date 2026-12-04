---
name: "Firecrawl MCP Server"
genre: "mcp-server"
url: "https://github.com/firecrawl/firecrawl-mcp-server"
repo: "firecrawl/firecrawl-mcp-server"
stars: 7960
forks: 952
open_issues: 200
size_kb: 8469
language: "JavaScript"
created: "2024-12-06"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/mintzdev/status/2119825945460678913"]
fetched_at: "2026-12-01T11:40:55.889917+00:00"
---

# Firecrawl MCP Server

## 出来ること

- MCPクライアントからFirecrawlの機能を利用できます。READMEではWeb検索、URLのMarkdown化、PDFや文書の解析、サイトのクロールとURL探索、ブラウザでのページ操作、複数ソースを使うAgentジョブ、ページ変更の監視、利用クレジットの確認などを案内しています。利用できるツールは接続方式や設定によって異なります。

## 目的・背景

- Firecrawlの機能を、MCPサーバー、CLI、SDK、API経由でエージェントから利用するためのサーバーです。

## 依存関係

- ホスト型MCP、npmパッケージ、またはセルフホストで利用できます。ホスト型のkeyless無料枠ではscrape・search・parseを利用できますが、crawl・map・agentなどにはAPIキーが必要とREADMEに記載されています。OAuthまたはAPIキーで接続すると、より多くのツールと高い利用上限が利用できます。

## 実行条件

- ホスト型は `https://mcp.firecrawl.dev/v2/mcp` に接続します。APIキーを使う場合はサーバーURLに含めず、MCPクライアントの安全なヘッダーまたはシークレット設定に置くようREADMEが案内しています。ローカル起動例は `FIRECRAWL_API_KEY=fc-YOUR_API_KEY npx -y firecrawl-mcp` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APIキー不要で始める場合は、MCPクライアントの接続先に `https://mcp.firecrawl.dev/v2/mcp` を設定します。キーを使う場合は同じURLを設定し、クライアントの安全なヘッダーまたはシークレット設定に `Authorization` とAPIキーを登録します。ローカル起動では `FIRECRAWL_API_KEY=fc-YOUR_API_KEY npx -y firecrawl-mcp` を使います。

## 変更履歴

- 2026-12-04: 初回登録
