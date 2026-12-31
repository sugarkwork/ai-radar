---
name: "apple-rag-mcp"
genre: "mcp-server"
url: "https://github.com/BingoWon/apple-rag-mcp"
repo: "BingoWon/apple-rag-mcp"
license: "MIT"
stars: 117
language: "TypeScript"
created: "2025-07-20"
updated: "2026-12-29"
forks: 0
open_issues: 4
commits_30d: 26
commit_cadence: "daily"
commits_90d: 100
size_kb: 8050
archived: false
flags: ["unverified"]
risk_notes: "README記載では匿名利用は週30回・毎分3回まで。アカウント利用は週50回・毎分5回、Proは週50,000回・毎分50回で週1ドルとされる。料金・上限はREADMEの記載に基づき、別途確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138628996002726078"]
fetched_at: "2026-12-31T17:11:19.719892+00:00"
---

# apple-rag-mcp

## 出来ること

- Apple開発者向けドキュメントとWWDCトランスクリプトを検索・閲覧・取得するMCPサーバーおよびCLI。READMEでは、検索は英語クエリ向けと説明されている。匿名アクセスはアカウントやAPIキーなしで試せると記載。

## 目的・背景

- AIエージェントが必要なApple公式資料だけを取得できるようにする。READMEによれば、検索結果には公式ページの抜粋とURLを返し、ページ取得では出典と取得 provenance を返す。

## 依存関係

- CLIの実行条件としてNode.js 22.20以上がREADMEに記載されている。ホスト型MCPへの接続はStreamable HTTPで、URLは https://mcp.apple-rag.com。

## 実行条件

- MCP対応エージェントからホスト型サービスへ接続するか、Node.js 22.20以上の環境で apple-rag-cli を利用する。README記載の匿名枠は週30回、毎分3回。ログインは試用に不要とされる。

対応言語: 検索ツールの説明では英語クエリを対象としている。その他の自然言語クエリ対応はREADME抜粋から確認できない。（出典: https://github.com/BingoWon/apple-rag-mcp）
日本語対応: 検索クエリは英語向けと明記。日本語クエリへの対応はREADME抜粋から確認できない。（出典: https://github.com/BingoWon/apple-rag-mcp）

## 最短手順

- MCP: エージェントのMCP設定に https://mcp.apple-rag.com を登録する。CLI: `npm install -g apple-rag-cli` の後、`apple-rag search "SwiftUI NavigationStack path binding" --limit 3 --json` を実行する。

## 変更履歴

- 2026-12-31: 初回登録
