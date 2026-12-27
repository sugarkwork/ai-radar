---
name: "DataComPy"
genre: "finance-quant"
url: "https://github.com/capitalone/datacompy"
repo: "capitalone/datacompy"
license: "Apache-2.0"
stars: 677
language: "Python"
created: "2018-03-23"
updated: "2026-12-14"
forks: 193
open_issues: 14
commits_30d: 20
commit_cadence: "daily"
commits_90d: 45
size_kb: 16503
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:45:41.712196+00:00"
---

# DataComPy

## 出来ること

- Pandas、Polars、Spark（classic／Spark Connect）、Snowflake／SnowparkのDataFrameやテーブルを比較し、統計情報や差異をレポートする。CLIでCSV、Parquet、JSON（対応バックエンドにより異なる）を比較でき、比較結果のJSON出力や差異に応じた終了コードにも対応するとREADMEに記載。

## 目的・背景

- READMEでは、PandasのDataFrame向けにSASのPROC COMPAREの代替を目指して作られ、単純なDataFrame.equalsより多くの統計情報と一致許容度の調整を提供すると説明している。

## 依存関係

- READMEではSparkやSnowflakeなどのバックエンド利用時にextrasのインストールを案内している（例：`datacompy[spark]`、`datacompy[snowflake]`）。バックエンドごとの詳細な依存条件はREADME本文に記載がない。

## 実行条件

- README記載の基本導入方法は`pip install datacompy`または`conda install datacompy`。対応Python版の具体的な範囲はREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install datacompy`で導入し、Pythonでは`PandasCompare(df1, df2, join_columns="id")`のように比較対象と結合キーを指定する。CLIでは例として`datacompy compare --left before.csv --right after.csv --on id`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
