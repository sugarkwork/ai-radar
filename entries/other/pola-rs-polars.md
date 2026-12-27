---
name: "Polars"
genre: "other"
url: "https://github.com/pola-rs/polars"
repo: "pola-rs/polars"
license: "MIT"
stars: 40913
language: "Rust"
created: "2020-05-13"
updated: "2026-12-26"
forks: 3352
open_issues: 3048
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 244834
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fgchiu/status/2124428946007818374"]
fetched_at: "2026-12-27T00:07:03.458502+00:00"
---

# Polars

## 出来ること

- DataFrame API、SQL、または両者を組み合わせて分析クエリを実行できる。READMEにはParquetファイルを読み込み、条件で絞り込み、顧客ごとに集計して並べ替えるPython例と、同等のSQL例が掲載されている。READMEはRust製、マルチスレッド・ベクトル化実行、ディスクへのspill、NVIDIA GPUによる任意の高速化、Apache Arrow形式でのデータ共有を機能として説明している。性能上の説明はREADME記載であり、ここでは独立検証していない。

## 目的・背景

- DataFrameおよびSQLワークロード向けの分析クエリエンジンとして公開されている。

## 依存関係

- READMEのPythonソースビルド手順ではRustコンパイラとmaturinが必要。通常のPython導入例は `pip install polars`。任意機能の依存関係の詳細はインストールガイド参照。

## 実行条件

- Python、Rust、Node.js、R、SQL向けのドキュメントがREADMEに掲載されている。Pythonの通常導入は `pip install polars`。ソースビルドはRustコンパイラとmaturinを用いる。古いCPUでは `LTS_CPU=1` の指定が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `pip install polars` で導入し、`import polars as pl` を実行する。READMEの例では `pl.scan_parquet(...)` でParquetを読み込み、filter、group_by、agg、sortをつなぎ、`collect()` で結果を取得する。

## 変更履歴

- 2026-12-27: 初回登録
