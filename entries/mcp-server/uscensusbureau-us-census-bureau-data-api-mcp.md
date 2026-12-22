---
name: "U.S. Census Bureau Data API MCP"
genre: "mcp-server"
url: "https://github.com/uscensusbureau/us-census-bureau-data-api-mcp"
repo: "uscensusbureau/us-census-bureau-data-api-mcp"
license: "CC0-1.0"
stars: 108
language: "TypeScript"
created: "2025-05-28"
updated: "2026-03-13"
forks: 34
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1267
archived: false
flags: ["unverified"]
risk_notes: "利用には有効なCensus Bureau Data APIキーが必要です。READMEに記載された手順の実用性・再現性は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:44:09.719312+00:00"
---

# U.S. Census Bureau Data API MCP

## 出来ること

- 公式READMEによると、このMCPサーバーはCensus Data APIなど米国国勢調査局の公式データをAIアシスタントに接続します。データセット一覧、データセットで利用可能な地理レベルの取得、集計データ取得、地理名からFIPSコード等の解決に使うツールが説明されています。READMEは一部データをローカルPostgreSQLコンテナに取り込み、検索を補う構成も説明しています。

## 目的・背景

- READMEは、米国国勢調査局の統計をAIアシスタントで利用可能にすることを目的として掲げています。データの主な取得元はCensus Data APIとされています。

## 依存関係

- READMEに記載された導入要件はDocker（例としてDocker Desktop）、Node 18以上、有効なCensus Bureau Data APIキーです。ローカルデータベースを用いる構成としてPostgreSQLコンテナが説明されています。

## 実行条件

- READMEの例では、プロジェクトをローカルに取得し、初回のみルートディレクトリで `docker compose --profile prod run --rm census-mcp-db-init sh -c "npm run migrate:up && npm run seed"` を実行してデータベースを初期化します。その後、MCPクライアントの設定にサーバー接続スクリプト `scripts/mcp-connect.sh` のパスと `CENSUS_API_KEY` 環境変数を設定し、AIアシスタントを起動します。手順はREADMEの記載であり、実行確認済みではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをローカルに取得します。
2. README記載の初回データベース初期化コマンドをルートディレクトリで実行します。
3. MCPクライアント設定の `args` に `scripts/mcp-connect.sh` の絶対パスを指定し、`env` に有効な `CENSUS_API_KEY` を設定します。
4. MCPクライアントを起動します。

上記は公式READMEの手順を要約したもので、実機での再現性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
