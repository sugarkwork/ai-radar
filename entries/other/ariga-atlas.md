---
name: "Atlas"
genre: "other"
url: "https://github.com/ariga/atlas"
repo: "ariga/atlas"
license: "Apache-2.0"
stars: 8884
language: "Go"
created: "2021-04-30"
updated: "2026-12-20"
forks: 389
open_issues: 285
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 18
size_kb: 17456
archived: false
flags: ["unverified"]
risk_notes: "READMEはApache-2.0と記載していますが、添付資料だけではライセンス本文や追加条件までは確認できません。公開プルリクエストを受け付けない方針がREADMEに記載されています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136099583470309501"]
fetched_at: "2026-12-24T15:44:12.925867+00:00"
---

# Atlas

## 出来ること

- データベーススキーマをコードとして管理し、宣言的またはバージョン管理型のマイグレーションを計画・適用する。READMEは、マイグレーションのlint、スキーマテスト、権限や行レベルセキュリティ、シードデータ、ドリフト検知なども機能として挙げている。

## 目的・背景

- READMEでは、データベースのスキーマ管理とマイグレーションをDevOps方式で扱うツールと説明している。安全性・予測可能性を重視し、CI/CDや本番データベースへ接続するツールとして変更を管理することを目的に掲げている。

## 依存関係

- READMEに記載された導入方法は、macOS/Linux向けインストーラー、Homebrew、Docker、NPM。スキーマ適用例ではPostgreSQLの接続先、スキーマファイル、開発用URLを指定している。

## 実行条件

- READMEはPostgreSQL、MySQL、MariaDB、SQL Server、SQLite、ClickHouse、Redshift、Oracle、Snowflake、CockroachDB、TiDB、Databricks、Spanner、Aurora DSQL、Azure Fabricを対応データベースとして列挙している。実際の利用には対象データベースへの接続情報が必要となる例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `brew install ariga/tap/atlas`。既存スキーマの確認は `atlas schema inspect -u "postgres://localhost:5432/mydb"`。HCLファイルをPostgreSQLへ適用する例は `atlas schema apply --url "postgres://localhost:5432/mydb" --to file://schema.hcl --dev-url "docker://postgres/16/dev"`。

## 変更履歴

- 2026-12-24: 初回登録
