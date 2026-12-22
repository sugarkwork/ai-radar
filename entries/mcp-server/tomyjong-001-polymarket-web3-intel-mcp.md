---
name: "polymarket-web3-intel-mcp"
genre: "mcp-server"
url: "https://github.com/tomyjong-001/polymarket-web3-intel-mcp"
license: "unknown"
flags: ["unverified"]
risk_notes: "収益性は未確認。READMEが示すシグナルは取引利益を保証しない。ホスト型決済エンドポイントの稼働状況と入金実績は不明。 GitHub APIでライセンスを確認できていません。"
repo: "tomyjong-001/polymarket-web3-intel-mcp"
stars: 1
forks: 0
open_issues: 0
size_kb: 12
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:49:44.178157+00:00"
---

# polymarket-web3-intel-mcp

## 出来ること

- READMEによると、Polymarketの構造的な価格差や市場候補、Web3監査バウンティの取得、x402 APIの情報取得をMCP経由で提供する。価格差は取引成立や収益を保証しない。

## 目的・背景

- AIエージェントから市場情報やバウンティを参照するためのMCPサーバー。別途、Base USDCによる従量課金APIの構成も掲載されている。

## 依存関係

- READMEではMCPサーバーは外部パッケージ依存なし、APIキー不要と説明されている。課金サーバーのローカル起動にはウォレットアドレスの指定例がある。

## 実行条件

- MCPサーバーはNode.js 20以上。Claude Desktop等のMCP設定にNode実行コマンドとスクリプトの絶対パスを指定する。Cloudflare Workersへのデプロイ手順も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は `git clone https://github.com/tomyjong-001/polymarket-web3-intel-mcp.git`、`cd polymarket-web3-intel-mcp`、`node ./bin/mcp.mjs`。クライアントの `mcpServers` に `command: node` と `args` の絶対パスを設定する。

## 変更履歴

- 2026-12-22: 初回登録
