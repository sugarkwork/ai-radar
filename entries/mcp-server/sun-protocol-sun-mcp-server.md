---
name: "SUN MCP Server"
genre: "mcp-server"
url: "https://github.com/sun-protocol/sun-mcp-server"
flags: ["unverified"]
risk_notes: "ホスト版の稼働状況と実際の権限制御は未検証。ウォレット未設定でもstdio・認証付きHTTPではカスタムOpenAPIの書き込み操作が利用可能な場合がある。読み取り専用にはMCP_READ_ONLY=trueを設定する。"
repo: "sun-protocol/sun-mcp-server"
stars: 0
forks: 2
open_issues: 0
size_kb: 1585
language: "TypeScript"
created: "2026-03-05"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 36
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KaelricVaedrin/status/2122884497972535631"]
fetched_at: "2026-12-23T10:37:38.299528+00:00"
---

# SUN MCP Server

## 出来ること

- READMEによると、TRON上のトークン価格、プール統計、流動性ポジション、ファーミング報酬を照会し、SUNSwap V2・V3・V4の交換経路と価格影響を見積もれる。ウォレット設定時は交換や流動性管理、コントラクトへの書き込みも可能とされる。公式ホスト版は読み取り専用。

## 目的・背景

- AIクライアントをSUN.IO / SUNSWAPのDeFi機能にMCP経由で接続する。READMEではローカルのstdioとリモートのStreamable HTTPを案内している。

## 依存関係

- ローカル実行には対応するNode.jsとMCPクライアントが必要。ウォレット利用時はagent-walletを別途導入・設定する。

## 実行条件

- README指定のNode.jsは >=22.23.4 <23 または >=24.22.1 <25。HTTPは原則MCP_AUTH_TOKENによる認証を設定する。認証なしHTTPはウォレット・外部API認証情報・書き込みツールを無効化した読み取り専用構成に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Streamable HTTP対応のClaude CLIで `claude mcp add --transport http sun-mcp-server https://mcp.sun.io/mcp` を実行して公式ホスト版を登録する。ローカル版は `npm install -g @sun-protocol/sun-mcp-server` の後、`claude mcp add sun-mcp-server sun-mcp-server` で登録する。

## 変更履歴

- 2026-12-23: 初回登録
