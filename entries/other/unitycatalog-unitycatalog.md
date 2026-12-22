---
name: "Unity Catalog"
genre: "other"
url: "https://github.com/unitycatalog/unitycatalog"
repo: "unitycatalog/unitycatalog"
license: "Apache-2.0"
language: "Java"
created: "2024-06-13"
updated: "2026-12-21"
archived: false
stars: 4355
forks: 791
open_issues: 570
size_kb: 44389
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Future2030728/status/2134334907732361265"]
fetched_at: "2026-12-21T18:33:51.026757+00:00"
---

# Unity Catalog

## 出来ること

- 公式READMEでは、テーブル、ファイル、関数、AIモデルなどの資産をカタログ化し、ガバナンス、監査、アクセス制御を行うためのオープンなAPIと実装として説明されています。Delta Lake、Apache Iceberg、Apache Hudi、Parquet、JSON、CSVなどの形式に対応すると記載されています。

## 目的・背景

- データとAI資産を単一のカタログで管理し、オープンAPIを通じて複数の計算エンジンから利用することを目指すプロジェクトです。READMEではLF AI and Data Foundationのsandbox projectと説明されています。

## 依存関係

- ビルドにはsbtを使用します。READMEのクイックスタートではJDK 17以降が必要とされ、17、21、25でテスト済みと記載されています。DuckDB連携にはDuckDB 1.0とuc_catalog、delta拡張が必要です。

## 実行条件

- READMEの例では、リポジトリを取得して `build/sbt package` を実行し、`bin/start-uc-server` でサーバーを起動します。CLIの例はサーバー起動後に `bin/uc table list --catalog unity --schema default` などを実行します。APIの安定性は保証されておらず、現在も変更されるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JDK 17以降を用意し、リポジトリのルートで `build/sbt package`、続けて `bin/start-uc-server` を実行します。別ターミナルから `bin/uc table list --catalog unity --schema default` でテーブル一覧を確認できます。

## 変更履歴

- 2026-12-22: 初回登録
