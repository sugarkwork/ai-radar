---
name: "PyTorch Forecasting"
genre: "finance-quant"
url: "https://github.com/sktime/pytorch-forecasting"
repo: "sktime/pytorch-forecasting"
license: "MIT"
stars: 5037
language: "Python"
created: "2020-07-03"
updated: "2026-12-22"
forks: 995
open_issues: 945
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 43
size_kb: 40667
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとv2はベータ版でAPIが不安定なため、本番パイプラインにはv1を推奨。金融市場での予測精度や運用上の有効性は、このREADMEからは確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:45:26.856282+00:00"
---

# PyTorch Forecasting

## 出来ること

- PyTorchベースの時系列予測パッケージ。READMEでは、時系列データセット、学習用の基底モデル、複数のニューラルネットワーク構成、複数期間の予測指標、Optunaによるハイパーパラメータ調整を提供すると説明している。Temporal Fusion Transformer、N-BEATS、N-HiTS、DeepAR、PatchTST、LSTM、GRUなどを挙げている。

## 目的・背景

- 実務や研究でのニューラルネットワークによる時系列予測を簡便にし、柔軟性と扱いやすい既定値を提供することを目指すとREADMEに記載。市場予測への有効性や性能は確認されていない。

## 依存関係

- PyTorchを基盤とし、PyTorch Lightningを使ってCPUおよび単一・複数GPUでの学習に対応するとREADMEに記載。MQF2損失を使う場合は `pytorch-forecasting[mqf2]` の追加インストール手順がある。

## 実行条件

- READMEにはCPUおよび単一・複数GPUでの学習に対応するとある。Windowsでは先に指定のPyTorchインストール手順を実行するよう案内している。対応するPython・OSの詳細条件は添付README本文からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常は `pip install pytorch-forecasting`。Windowsでは先に `pip install torch -f https://download.pytorch.org/whl/torch_stable.html` を実行する。READMEの利用例では、pandas DataFrameを `TimeSeriesDataSet` に変換してから、PyTorch Lightning Trainerで学習する。v2 APIはベータで不安定とされ、本番パイプラインにはv1が推奨されている。

## 変更履歴

- 2026-12-23: 初回登録
