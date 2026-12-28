---
name: "BookOrbit"
genre: "other"
url: "https://github.com/bookorbit/bookorbit"
repo: "bookorbit/bookorbit"
license: "AGPL-3.0"
stars: 9092
language: "TypeScript"
created: "2026-05-09"
updated: "2026-12-28"
forks: 694
open_issues: 787
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 138756
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/fhwofjow51260/status/2130642814447047021"]
fetched_at: "2026-12-28T12:48:18.035972+00:00"
---

# BookOrbit

## 出来ること

- 電子書籍、PDF、オーディオブック、コミックをまとめて管理するセルフホスト型の読書プラットフォーム。READMEでは、ウェブ、iPhone、iPad、Apple Watch、Android、Kobo、KOReader間で読書位置などを同期できると説明されています。OPDS、Send-to-Kindle、複数ユーザー、読書統計なども記載されています。

## 目的・背景

- 読書・聴取用コンテンツを一つのライブラリにまとめ、利用者が管理するインフラ上で運用するためのオープンソースプロジェクトです。

## 依存関係

- READMEのクイックスタートではDocker ComposeとPostgreSQLを使用します。

## 実行条件

- README記載の導入手順では、サーバー上にDocker Composeを用意し、書籍ファイル用フォルダとアプリ・PostgreSQL用データフォルダを作成します。`.env`に`APP_URL`、`BOOKS_HOST_PATH`、`POSTGRES_PASSWORD`、`JWT_SECRET`、`SETUP_BOOTSTRAP_TOKEN`を設定して起動します。書籍フォルダの所有者がUID 1000以外の場合は`PUID`と`PGID`の設定が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Quick Start (Docker)」に従い、作業フォルダと`books`、`data/app`、`data/postgres`を作成し、公式リポジトリから`.env.example`と`docker-compose.yml`を取得します。`.env`の必須値を設定して`docker compose up -d`を実行し、ブラウザで開いてセットアップを完了します。秘密値の生成例として`openssl rand -hex`が記載されています。

## 変更履歴

- 2026-12-28: 初回登録
