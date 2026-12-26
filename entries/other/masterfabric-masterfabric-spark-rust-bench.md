---
name: "MasterFabric Spark Rust Bench"
genre: "other"
url: "https://github.com/masterfabric/masterfabric-spark-rust-bench"
repo: "masterfabric/masterfabric-spark-rust-bench"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 46
size_kb: 2946
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスはunknown。READMEのベンチマーク結果は作者が記載したApple M4 Pro環境での測定で、別環境での再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:16:48.764716+00:00"
---

# MasterFabric Spark Rust Bench

## 出来ること

- 同一の6種類の分析SQLをPySpark、Scala Spark、Polars、Apache DataFusion、DuckDBで実行し、Parquetデータの10M〜200M行で比較する。50M・200M行ではSparkが書き込んだIcebergテーブルの読み込みも扱う。READMEにはクエリ結果の一致確認、実行時間とメモリの作者測定値、DataFusionのメモリ増加を抑える環境変数設定、およびSparkのTIMESTAMPとTIMESTAMP_NTZによるIcebergプルーニングの差が記載されている。

## 目的・背景

- READMEは、単一マシンで処理できるジョブにおけるSparkと単一ノードエンジンの比較、PySparkとScala Sparkの差、UDFのコスト、データ規模による性能差、Icebergテーブルの読み込みを検討するベンチマークとして説明している。

## 依存関係

- READMEに登場する構成要素はPySpark、Scala Spark、Polars、Apache DataFusion、DuckDB、Parquet、Apache Iceberg。IcebergテーブルはIceberg 1.8.1とHadoop catalogで作成したと記載されている。個別の依存パッケージ一覧はここで提供されたREADME本文から確認できない。

## 実行条件

- 作者の測定環境はApple M4 Pro上のColima VM、6 vCPU、10 GiB。各エンジンのコンテナ制限は6 CPU、8 GiBと記載。READMEにはDataFusionの200M行実行でMIMALLOC_TARGET_SEGMENTS_PER_THREAD=2を設定した測定があり、DF_MIMALLOC_SEGMENTS=0で無効化できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された設定例では、DataFusionのベンチマーク実行時にMIMALLOC_TARGET_SEGMENTS_PER_THREAD=2を設定する。SparkのTIMESTAMP_NTZプルーニング再現例はexamples/spark_ntz_pruningにあると案内されている。具体的な起動コマンドは提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-26: 初回登録
