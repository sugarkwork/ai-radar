---
name: "moe-expert-forecast"
genre: "model-serving"
url: "https://github.com/grdi1/moe-expert-forecast"
flags: ["unverified"]
risk_notes: "READMEの実機速度・キャッシュヒット率は作者による報告で、独立検証は未確認。記載の構成ではQwen3.8-Flash-Nextと特定環境を使用し、別モデルは個別の記録・学習、別マシンは転送パラメーターの調整が必要。出力品質は測定されていない。ループ型モデルへの効果は未検証の予想。"
repo: "grdi1/moe-expert-forecast"
stars: 11
forks: 3
open_issues: 0
size_kb: 17688
language: "Python"
created: "2026-12-23"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137076632787796129"]
fetched_at: "2026-12-27T12:00:52.507728+00:00"
---

# moe-expert-forecast

## 出来ること

- MoEモデルで次に必要となるexpertを予測し、GPUへ事前転送するための予測器、学習コード、swap制御、キャッシュシミュレーターを提供する。READMEでは、作者の実機測定として、調整済みの既存キャッシュ規則に対し推論速度が約8%向上したと報告している。これは作者の測定結果であり、独立検証ではない。

## 目的・背景

- expertの一部がGPUメモリに収まらず通常メモリから転送されるMoE推論で、過去の利用履歴、モデルのhidden state、話題変化の兆候から今後使うexpertを予測して転送待ちを減らす。READMEの実機結果は2枚の24 GB GPU、特定のモデルとマシンでの測定。全expertがGPUに載る場合は利得がないと作者は記載している。

## 依存関係

- シミュレーターはPython 3.10以上とNumPy。学習にはPyTorchが使われる。推論エンジン連携はStrataのfork側にあり、README記載の実行エンジンはC++/CUDA。

## 実行条件

- シミュレーターはGPUや言語モデルなしで実行可能。READMEの実機評価はXeon W-2135、RAM 128 GB、PCIe 3.0の1台で実施したと作者が記載。別モデルでは個別のexpert利用記録と学習が必要で、別マシンでは転送パラメーターの調整が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- シミュレーターは `pip install -e .` の後に `python -m expert_forecast.simulate` を実行する。合成データ学習は `pip install -e ".[dev]"`、続けて `python examples/train_on_synthetic.py`。独自モデルではforkでroutingとhidden stateを記録し、`python -m expert_forecast.recording`、`python -m expert_forecast.train`、`python -m expert_forecast.export` の順に実行する。READMEには各コマンド例が掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
