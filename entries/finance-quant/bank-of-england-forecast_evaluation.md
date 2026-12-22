---
name: "Forecast Evaluation Package"
genre: "finance-quant"
url: "https://github.com/bank-of-england/forecast_evaluation"
repo: "bank-of-england/forecast_evaluation"
license: "MIT"
stars: 34
language: "Jupyter Notebook"
created: "2026-01-07"
updated: "2026-12-21"
forks: 14
open_issues: 24
commits_30d: 24
commit_cadence: "daily"
commits_90d: 71
size_kb: 6475
archived: false
flags: ["unverified"]
risk_notes: "READMEには必要なPythonバージョンや依存パッケージの一覧が記載されていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:50:57.317775+00:00"
---

# Forecast Evaluation Package

## 出来ること

- 経済予測データの可視化、精度・偏り・効率性に関する統計検定、RMSE・MAE・中央値絶対誤差などの精度指標を提供します。予測ヴィンテージ、実績値、予測誤差の図や、ポイント予測および分位点ベースの密度予測を扱えます。密度予測には分布図や実績値表示があり、Python APIで分布を構築した後にCRPS・PIT診断も利用できます。ダッシュボードで分析結果を対話的に確認できます。

## 目的・背景

- 経済予測の精度、偏り、効率性を分析・可視化するためのPythonパッケージです。Bank of Englandの2026 Forecast Evaluation Reportで使用された組み込みデータを読み込めるほか、同銀行の2026 Forecast Evaluation Macro Technical Paperの結果を再現するノートブックが案内されています。

## 依存関係

- READMEはデータ形式としてpandasのDataFrameを指定しています。依存パッケージの一覧はREADMEに記載されていません。

## 実行条件

- READMEに示された導入方法はPyPIからの`pip install forecast_evaluation`、または公式リポジトリをcloneして`pip install -e .`を実行する方法です。Pythonの必要バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install forecast_evaluation`で導入します。
2. 予測と実績値をREADME所定の列を持つpandas DataFrameとして用意します。
3. `import forecast_evaluation as fe`の後、`fe.ForecastData(forecasts_data=forecasts_dataframe, outturns_data=outturns_dataframe)`で予測データを読み込みます。
4. `forecast_data.run_dashboard()`でダッシュボードを起動します。

## 変更履歴

- 2026-12-22: 初回登録
