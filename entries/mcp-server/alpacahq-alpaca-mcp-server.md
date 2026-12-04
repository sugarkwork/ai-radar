---
name: "Alpaca MCP Server"
genre: "mcp-server"
url: "https://github.com/alpacahq/alpaca-mcp-server"
repo: "alpacahq/alpaca-mcp-server"
license: "MIT"
stars: 1127
language: "Python"
created: "2025-06-03"
updated: "2026-11-24"
forks: 373
open_issues: 33
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 14
size_kb: 1563
archived: false
flags: ["unverified"]
risk_notes: "取引操作を提供するサーバーです。READMEはAlpaca APIキーの設定を案内しています。ChatGPTやClaude MobileなどリモートMCPが必要な環境では、このパッケージはリモートMCP認証を設定しないため、APIキーを設定したまま公開インターネットに直接公開しないようREADMEが注意しています。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/51bodila/status/2126442784148337083"]
fetched_at: "2026-11-29T01:38:11.691722+00:00"
---

# Alpaca MCP Server

## 出来ること

- READMEは、Alpaca Trading API向けのMCPサーバーとして、株式、オプション、暗号資産、ポートフォリオ管理、リアルタイム市場データを扱うと説明しています。

## 目的・背景

- Claude、Cursor、VS CodeなどのAIアシスタントから、自然言語でAlpaca Trading APIの操作を行えるようにするサーバーです。V2はFastMCPとOpenAPIを使った全面書き換えで、V1とはツール名・パラメーター・設定が異なり、互換性がないとREADMEに記載されています。

## 依存関係

- README記載の前提条件はPython 3.10以上、uv、Alpaca Trading APIキー、MCPクライアントです。

## 実行条件

- READMEでは、MCPクライアント設定にuvxで起動するコマンドとALPACA_API_KEY、ALPACA_SECRET_KEYを設定し、クライアントを再起動する方法を案内しています。APIキーは紙取引アカウントから取得する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントの設定にサーバー名alpaca、commandをuvx、argsを["alpaca-mcp-server"]として登録し、ALPACA_API_KEYとALPACA_SECRET_KEYを環境変数に設定してクライアントを再起動します。利用可能なツールを制限する場合はALPACA_TOOLSETSを使う手順がREADMEにあります。

## 変更履歴

- 2026-12-04: 初回登録
