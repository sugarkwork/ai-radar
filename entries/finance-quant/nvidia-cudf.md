---
name: "NVIDIA cuDF"
genre: "finance-quant"
url: "https://github.com/NVIDIA/cudf"
repo: "NVIDIA/cudf"
license: "Apache-2.0"
stars: 9842
language: "C++"
created: "2017-05-07"
updated: "2026-12-23"
forks: 1186
open_issues: 1654
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 250917
archived: false
flags: ["unverified"]
risk_notes: "READMEはOS・GPUドライバー・対応CUDA版の詳細を別のシステム要件資料に案内しており、この添付本文だけでは具体的な実行条件を確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:22.520348+00:00"
---

# NVIDIA cuDF

## 出来ること

- GPUアクセラレーションによる表形式データ処理を提供する。PythonのcuDFはpandasに似たDataFrame APIを備え、既存のpandasコードを実行するcudf.pandas、PolarsのGPUエンジン、Dask DataFrameのGPUバックエンドも含む。

## 目的・背景

- NVIDIA CUDA-Xの一部として、表形式データ処理をGPUで実行するためのライブラリ群。

## 依存関係

- READMEには具体的な依存パッケージ一覧の記載なし。

## 実行条件

- OS、GPUドライバー、対応CUDA版はREADMEからシステム要件資料へ案内されているが、添付README本文には具体的な要件の値はない。pipではCUDAメジャー版に合う`-cu##`サフィックスを選ぶよう記載されている。

対応言語: Python APIを提供。自然言語の入力・出力対応についてREADMEに記載なし。（出典: https://github.com/NVIDIA/cudf）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは`import cudf`の後、`cudf.read_parquet("data.parquet")`で読み込み、`dropna().groupby(["A", "B"]).mean()`のように処理する。既存のpandasスクリプトは`python -m cudf.pandas script.py`で実行できる。READMEにはpipおよびcondaによるインストール例も掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
