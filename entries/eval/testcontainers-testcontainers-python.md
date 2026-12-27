---
name: "Testcontainers Python"
genre: "eval"
url: "https://github.com/testcontainers/testcontainers-python"
repo: "testcontainers/testcontainers-python"
license: "Apache-2.0"
stars: 2354
language: "Python"
created: "2017-03-22"
updated: "2026-12-23"
forks: 414
open_issues: 210
commits_30d: 23
commit_cadence: "daily"
commits_90d: 28
size_kb: 6849
archived: false
flags: ["unverified"]
risk_notes: "実行にはDocker環境が必要だが、README本文ではDockerの具体的なバージョンや対応OSを確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136865371554754908"]
fetched_at: "2026-12-27T03:19:18.966638+00:00"
---

# Testcontainers Python

## 出来ること

- Dockerコンテナを機能テストおよび統合テストで利用する。READMEの例ではPostgreSQL 16コンテナを起動し、SQLAlchemy互換の接続URLを取得してデータベースへ接続する。

## 目的・背景

- テストで実際の依存サービスをコンテナとして利用するためのPythonライブラリ。

## 依存関係

- Docker環境が必要。READMEのPostgreSQL例ではSQLAlchemyも使用している。

## 実行条件

- Pythonから利用する。READMEにはPythonの対応バージョンを示すバッジがあるが、添付本文には具体的なバージョン範囲が含まれていない。Dockerの対応OS・バージョンも本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `from testcontainers.postgres import PostgresContainer`でPostgreSQLコンテナを作成し、`with PostgresContainer("postgres:16") as postgres:`のブロック内で`postgres.get_connection_url()`を使って接続する。README例ではSQLAlchemyの`create_engine`と`engine.begin()`を使い、`select version()`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
