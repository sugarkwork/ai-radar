---
name: "DbGate"
genre: "other"
url: "https://github.com/dbgate/dbgate"
repo: "dbgate/dbgate"
license: "GPL-3.0"
stars: 7435
language: "JavaScript"
created: "2019-12-24"
updated: "2026-12-20"
forks: 523
open_issues: 490
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 44690
archived: false
flags: ["unverified"]
risk_notes: "Amazon Redshift、libSQL/Turso、Cloudflare D1など一部のデータベース接続とGraphQL・OData・OpenAPI対応はPremiumと記載。一般利用時のプラン別機能・料金条件はこのREADMEだけでは不明。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137618081476415741"]
fetched_at: "2027-01-01T21:43:36.094412+00:00"
---

# DbGate

## 出来ること

- 公式READMEでは、SQLエディター、テーブルデータの閲覧・編集、スキーマ編集・比較、ER図、ビジュアルクエリデザイナー、MongoDBのJSON表示、Redis操作、データのインポート・エクスポート、チャート、プラグイン拡張などを案内している。対応データベースにはMySQL、MariaDB、PostgreSQL、SQL Server、Oracle、SQLite、DuckDB、MongoDB、Redisなどが含まれる。一部データベースとAPI接続機能はPremiumと記載。

## 目的・背景

- 複数のデータベースを扱うためのクロスプラットフォームなデータベース管理ツールとして説明されている。

## 依存関係

- READMEの設計目標では、フロントエンドにSvelte、バックエンドにNode.js・Express.jsとデータベース接続ドライバー、アプリ版にElectronを挙げている。

## 実行条件

- Windows・Linux・Mac向けアプリとして、またはサーバー上のDockerコンテナとクライアントのWebブラウザーで利用できるとREADMEに記載。Web版はNPMパッケージまたはDockerイメージとして案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用Web環境はリポジトリで `yarn` を実行後、`yarn start`。より細かく起動する場合は依存パッケージをインストールし、別々の端末で `yarn start:api`、`yarn start:web`、`yarn lib` を実行する。これはREADME記載の開発手順であり、一般利用者向けのインストール手順ではない。

## 変更履歴

- 2027-01-01: 初回登録
