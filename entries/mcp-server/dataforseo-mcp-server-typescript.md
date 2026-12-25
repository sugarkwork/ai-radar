---
name: "DataForSEO MCP Server"
genre: "mcp-server"
url: "https://github.com/dataforseo/mcp-server-typescript"
flags: ["unverified"]
risk_notes: "添付READMEではAPI利用料金や利用上限を確認できない。"
repo: "dataforseo/mcp-server-typescript"
stars: 275
forks: 119
open_issues: 6
size_kb: 801
language: "TypeScript"
created: "2025-04-10"
updated: "2026-12-09"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:38:25.630194+00:00"
---

# DataForSEO MCP Server

## 出来ること

- DataForSEOのAPIドキュメント検索と認証付きAPIリクエストをMCPまたはCLIから利用できる。SERPや被リンクのAPIにアクセスでき、応答フィールドも設定で絞り込める。

## 目的・背景

- LLMエージェントからDataForSEOのAPI仕様を参照し、APIリクエストを送るための接続手段。READMEによるとv3が現行で、以前のv2+は非推奨。

## 依存関係

- READMEの起動例ではnpxを使用する。CLIとstdio MCPにはDataForSEOのAPIログイン情報が必要。HTTP MCPではOAuth 2.0を利用できる。

## 実行条件

- 標準起動はstdio。HTTPは `--mode http` で起動し、既定ポートは3000。`PORT` で変更できる。CLIとstdioでは `DATAFORSEO_LOGIN` と `DATAFORSEO_PASSWORD` を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APIログイン情報を環境変数に設定し、`npx dataforseo-mcp-server@latest` を実行する。CLIで仕様を確認する場合は `npx dataforseo-mcp-server docs index` を使う。CursorやClaude DesktopではREADMEの `mcpServers` 設定例を参照。

## 変更履歴

- 2026-12-25: 初回登録
