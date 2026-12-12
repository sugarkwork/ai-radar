---
name: "ChartDB"
genre: "other"
url: "https://github.com/chartdb/chartdb"
repo: "chartdb/chartdb"
license: "AGPL-3.0"
stars: 23230
language: "TypeScript"
created: "2024-08-05"
updated: "2026-12-06"
forks: 1540
open_issues: 167
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 68539
archived: false
flags: []
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121332270904819935"]
fetched_at: "2026-12-12T11:40:31.987547+00:00"
---

# ChartDB

## 出来ること

- 公式READMEによると、対応データベースのスキーマをクエリでJSONとして取得し、ChartDBで図として表示・編集・注釈付けできます。図から選択した方言のDDLを生成するAI機能も説明されています。README記載の対応DBはPostgreSQL（Supabase、Timescaleを含む）、MySQL、SQL Server、MariaDB、SQLite（Cloudflare D1を含む）、CockroachDB、ClickHouseです。

## 目的・背景

- データベーススキーマを可視化し、文書化やチームでの議論、構造の理解に使うためのWebベースの図編集ツールとして紹介されています。

## 依存関係

- ローカル開発・ビルド手順はnpmを使用します。AI機能にはOpenAI APIキー、またはカスタム推論サーバーのエンドポイントとモデル名のどちらか一方の設定が必要とREADMEに記載されています。

## 実行条件

- クラウド版の利用、またはローカル起動・ビルド・Docker実行が案内されています。ローカル起動は `npm install` の後に `npm run dev`。AI機能を使う場合はAPIキーまたはカスタム推論先の設定が必要です。READMEはPublic Betaと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWeb版手順: ChartDB.ioで「Go to app」を選び、使用するデータベースを選択。表示されたmagic queryをデータベースで実行し、得られたJSONをChartDBに貼り付けて表示・編集します。ローカル起動は `npm install`、続けて `npm run dev`。

## 変更履歴

- 2026-12-12: 初回登録
