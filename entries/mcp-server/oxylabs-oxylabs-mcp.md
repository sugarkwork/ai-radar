---
name: "Oxylabs MCP Server"
genre: "mcp-server"
url: "https://github.com/oxylabs/oxylabs-mcp"
repo: "oxylabs/oxylabs-mcp"
license: "MIT"
stars: 107
language: "Python"
created: "2025-01-17"
updated: "2026-12-17"
forks: 29
open_issues: 2
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 30
size_kb: 1061
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、このリポジトリのWeb Scraper APIツールは既存顧客向け。新規連携には別のOxylabs Web API MCPサーバーを案内している。利用にはOxylabs Web Scraper APIのアカウントと認証情報が必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/stretchcloud/status/2137236315968258316"]
fetched_at: "2026-12-28T03:13:33.183324+00:00"
---

# Oxylabs MCP Server

## 出来ること

- Oxylabs Web Scraper APIをMCP経由で利用し、URLのスクレイピング、JavaScript描画、地域指定、Markdown・HTML・リンク形式での出力、Google検索結果やAmazonの検索・商品ページの取得を行うツールを提供する。READMEではWeb Scraper APIの既存顧客向けとされている。

## 目的・背景

- AIモデルとウェブの間をつなぎ、取得したページ内容をAIで扱いやすい形式にするMCPサーバー。READMEはCAPTCHA対応や195以上の国からの地域指定にも言及している。

## 依存関係

- 利用にはOxylabs Web Scraper APIアカウントとAPIトークン、またはユーザー名・パスワードが必要。ローカル実行ではuvパッケージマネージャーを使う方法が案内されている。

## 実行条件

- ホスト型サーバーは https://mcp.oxylabs.io/mcp に接続し、認証情報をリクエストヘッダーで渡す。ローカル実行はuvxでPyPIパッケージを起動する方法、またはローカルチェックアウトからuvで起動する方法がある。MCP streamable-HTTP transportでのセルフホスト手順も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントにホスト型URL https://mcp.oxylabs.io/mcp を登録し、README記載の形式でAPIトークンを認証ヘッダーに設定する。ローカル利用ではuvxを使う設定例と、OXYLABS_API_TOKEN環境変数を渡す例がREADMEにある。

## 変更履歴

- 2026-12-28: 初回登録
