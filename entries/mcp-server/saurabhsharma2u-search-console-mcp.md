---
name: "Search Console MCP"
genre: "mcp-server"
url: "https://github.com/saurabhsharma2u/search-console-mcp"
repo: "saurabhsharma2u/search-console-mcp"
stars: 347
forks: 34
open_issues: 1
size_kb: 1072
language: "TypeScript"
created: "2026-02-01"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 14
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:38:26.823794+00:00"
---

# Search Console MCP

## 出来ること

- Google Search Console、Bing Webmaster Tools、GA4、AdSenseの情報をMCP対応AIクライアントから参照するためのサーバー。READMEでは、検索順位やCTRの分析、キーワードの競合、異常検出、収益分析を紹介している。Googleの生成AI検索データを扱う機能と、通常の検索クエリから会話的な表現を検出する独自の推定機能がある。推定結果は引用実績の直接測定ではない。GSCの変更操作は初期状態で無効で、明示的な書き込み権限が必要とされる。

## 目的・背景

- 複数の検索・アクセス解析・広告管理画面に分散したデータを、AIエージェントから共通のツールとして扱うことを目的とする。著者は、データをエージェントへ渡す前にサーバー側で分析する設計を説明している。分析精度や作業時間の改善は独立測定していない。

## 依存関係

- MCP対応クライアントと、利用するサービスの認証情報が必要。GSCはOAuthまたはサービスアカウント、BingはAPIキー、GA4はサービスアカウント、AdSenseは読み取り専用OAuthを使用する。READMEの起動例ではnpxを利用する。必要なランタイムのバージョンは添付範囲では確認できない。

## 実行条件

- READMEはClaude Desktop、Cursor、AntigravityなどのMCPクライアントを例示する。標準の通信方式はstdio。SSE方式は非推奨とされ、利用時はBearerトークンが必要。OS別の対応範囲は添付範囲では確認できない。各サービスへのアクセスには対応するアカウント権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx search-console-mcp setup` を実行し、ブラウザーでGoogleアカウントを認証する。
2. MCPクライアントの設定に `{"mcpServers":{"search-console":{"command":"npx","args":["search-console-mcp"]}}}` を追加する。
3. クライアントを再起動する。
4. 「表示回数が多くCTRが低いページを調べて」と依頼する。Bing、GA4、AdSenseはREADMEにある各認証手順で追加接続する。

## 変更履歴

- 2026-12-25: 初回登録
