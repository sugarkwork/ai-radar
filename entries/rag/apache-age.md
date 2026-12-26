---
name: "Apache AGE"
genre: "rag"
url: "https://github.com/apache/age"
repo: "apache/age"
license: "Apache-2.0"
stars: 4986
language: "C"
created: "2020-07-01"
updated: "2026-11-23"
forks: 558
open_issues: 318
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 49224
archived: false
flags: ["unverified"]
risk_notes: "README記載の説明・機能・手順を掲載。実機での動作やAIエージェント／RAG用途での効果は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136725449552359687"]
fetched_at: "2026-12-26T15:14:35.490010+00:00"
---

# Apache AGE

## 出来ること

- PostgreSQL上でグラフデータを扱い、SQLおよびopenCypherでクエリできる。READMEは複数グラフのクエリ、階層的なグラフラベル、頂点・辺のプロパティインデックスを機能として挙げている。

## 目的・背景

- 公式READMEによると、既存のリレーショナルデータベース上にグラフデータベース機能を加えるPostgreSQL拡張。単一ストレージでリレーショナルとグラフのデータモデルを扱うことを基本原則としている。

## 依存関係

- PostgreSQLが必要。READMEは対応バージョンを11〜18と記載し、ソースビルドにはLinux上でgcc、readline、zlib、flex、bison等のライブラリを挙げている。

## 実行条件

- README記載のLinux/macOS向けソース導入では、対応PostgreSQLの`pg_config`を確認し、ソースディレクトリで`make install`を実行する。PostgreSQLのbinディレクトリがPATHにない場合は`make PG_CONFIG=/path/to/postgres/bin/pg_config install`を使う。Dockerでは`apache/age`イメージを取得してコンテナを起動する手順も記載。接続ごとに`CREATE EXTENSION age;`、`LOAD 'age';`、`SET search_path = ag_catalog, "$user", public;`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例は`docker pull apache/age`の後、`docker run --name age -p 5455:5432 -e POSTGRES_USER=postgresUser -e POSTGRES_PASSWORD=postgresPW -e POSTGRES_DB=postgresDB -d apache/age`で起動し、`docker exec -it age psql -d postgresDB -U postgresUser`でpsqlに入る。接続後、AGE拡張を作成・ロードしてsearch_pathを設定する。

## 変更履歴

- 2026-12-26: 初回登録
