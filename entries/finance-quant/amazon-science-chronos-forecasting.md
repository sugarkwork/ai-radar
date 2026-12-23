---
name: "Chronos"
genre: "finance-quant"
url: "https://github.com/amazon-science/chronos-forecasting"
flags: ["unverified"]
risk_notes: "金融市場での予測精度、売買戦略の収益性、手数料込みの実績は添付READMEでは確認できない。性能比較は作者の報告。"
repo: "amazon-science/chronos-forecasting"
stars: 6613
forks: 812
open_issues: 54
size_kb: 5857
language: "Python"
created: "2024-02-23"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 19
commits_90d: 20
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:05:01.887206+00:00"
---

# Chronos

## 出来ること

- Chronos-3は単変量・多変量・共変量を用いた時系列予測に対応し、確率的な分位点予測を生成する。予測期間の合計・最大・最小も予測できる。自然言語による予測誘導はLLMで記述を変換してから予測する方式。Chronos-2、Chronos-Bolt、従来のChronosもサポートされる。

## 目的・背景

- 事前学習済みモデルを時系列予測に利用するためのインターフェース。市場データなどの予測研究に応用できるが、READMEの例は電力価格であり、売買やバックテストの実行例は確認できない。

## 依存関係

- READMEの例ではchronos-forecasting>=3.0とpandas[pyarrow]を使用する。自然言語による予測誘導にはLLMを使用する。その他の依存パッケージの詳細は添付READMEでは確認できない。

## 実行条件

- 例ではCUDA上でamazon/chronos-3-baseを読み込む。READMEによればtiny、miniはCPU向け、smallは多数コアのCPUまたはGPU向け、baseとlargeはGPUが必要。モデルとサンプルデータを取得する例が掲載されている。対応OSとPythonの最低バージョンは添付READMEでは不明。ライセンスはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install "chronos-forecasting>=3.0"` と `pip install 'pandas[pyarrow]'` を実行する。
2. `from chronos import Chronos3Pipeline` で読み込む。
3. `pipeline = Chronos3Pipeline.from_pretrained("amazon/chronos-3-base", device_map="cuda")` でモデルを準備する。
4. `pd.read_parquet` で過去データを読み込み、必要なら将来の共変量も用意する。
5. `pipeline.predict_df(context_df, future_df=future_df, prediction_length=24, quantile_levels=[0.1,0.5,0.9], id_column="id", timestamp_column="timestamp", target="target")` で予測する。

## 変更履歴

- 2026-12-23: 初回登録
