---
name: "GluonTS"
genre: "finance-quant"
url: "https://github.com/awslabs/gluonts"
repo: "awslabs/gluonts"
stars: 5275
forks: 852
open_issues: 508
size_kb: 14787
language: "Python"
created: "2019-05-15"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:06.666839+00:00"
---

# GluonTS

## 出来ること

- READMEは、PyTorchベースの深層学習モデルを中心に、確率的な時系列モデリングを行うPythonパッケージと説明している。例ではDeepARで予測し、確率分布と50%・90%予測区間を表示する。

## 目的・背景

- 単一の予測値に限らず、予測分布として結果を扱う例を示している。READMEの例は航空旅客数データを使った時系列予測であり、市場データでの性能や取引成果を示すものではない。

## 依存関係

- READMEの例はPyTorch対応のGluonTS、pandas、matplotlibを使用する。インストール例は `uv pip install "gluonts[torch]"` または `pip install "gluonts[torch]"`。

## 実行条件

- READMEではPython 3.11〜3.14を要件としている。例はCSVデータを読み込み、学習データとテストデータに分け、DeepARを学習して予測を描画する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`PandasDataset`でCSVを読み込み、`split`でデータを分割する。`DeepAREstimator(prediction_length=12, freq="M", trainer_kwargs={"max_epochs": 5})`を学習し、`model.predict`で予測して描画する。これはREADME掲載の例であり、ここで実行・検証したものではない。

## 変更履歴

- 2026-12-23: 初回登録
