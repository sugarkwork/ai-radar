---
name: "dlt (data load tool)"
genre: "other"
url: "https://github.com/dlt-hub/dlt"
repo: "dlt-hub/dlt"
license: "Apache-2.0"
stars: 6244
language: "Python"
created: "2022-01-26"
updated: "2026-12-24"
forks: 717
open_issues: 509
commits_30d: 70
commit_cadence: "daily"
commits_90d: 100
size_kb: 130339
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135769400087392262"]
fetched_at: "2026-12-24T05:16:25.206202+00:00"
---

# dlt (data load tool)

## 出来ること

- REST API、SQLデータベース、ローカルやクラウドのファイル、pandas・Polars・ArrowのDataFrame等からデータを読み込み、DuckDB、BigQuery、Snowflake、PostgreSQLなどの保存先へロードするPythonライブラリ。READMEではAPIのページネーション、スキーマ推論・型付け、保存先のDDLや型変換、ステージング、スキーマ変更への対応も説明されている。これらはREADMEによる機能説明で、独立した性能・信頼性評価は行っていない。

## 目的・背景

- READMEは、扱いにくい・非構造化のデータソースを構造化された型付きデータセットへロードするライブラリと説明している。既存のPythonコードやワークフローに組み込む設計を掲げている。

## 依存関係

- Pythonパッケージとしてpipで導入する。READMEにある基本導入は `pip install dlt`。DuckDB等の保存先やソースに応じた追加依存関係はextrasで導入する例が示されている（例: `pip install "dlt[duckdb]"`）。

## 実行条件

- README記載のPython対応範囲は3.10〜3.14。Python 3.14は一部optional extrasが未対応のためexperimentalとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install "dlt[duckdb]"` でDuckDB用extrasを含めて導入する。2. `dlt.sources.rest_api.rest_api_source` でAPIのbase URLとresource endpointを宣言する。3. `dlt.pipeline(destination="duckdb", dataset_name="spotify_data")` でpipelineを作成する。4. `pipeline.run(source)` で抽出・正規化・ロードを実行する。これは公式READMEのQuick Startに記載された例であり、ここでは実行検証していない。

## 変更履歴

- 2026-12-24: 初回登録
