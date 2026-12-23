---
name: "TensorFlow Probability"
genre: "finance-quant"
url: "https://github.com/tensorflow/probability"
repo: "tensorflow/probability"
license: "Apache-2.0"
stars: 4453
forks: 1134
open_issues: 743
size_kb: 155368
language: "Jupyter Notebook"
created: "2017-10-23"
updated: "2026-11-09"
archived: false
commits_30d: 0
commits_90d: 13
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:40.030660+00:00"
---

# TensorFlow Probability

## 出来ること

- TensorFlow上で確率的推論と統計解析を行うライブラリ。READMEでは確率分布、変数変換、確率モデルの構築、MCMCや変分推論などを説明している。READMEに金融市場予測や投資効果の検証は記載されていない。

## 目的・背景

- 確率的手法を深層ネットワークと統合し、自動微分による勾配ベース推論や、大規模データ・モデルへの対応を提供するとREADMEは説明している。

## 依存関係

- TensorFlow ProbabilityのパッケージにTensorFlowは含まれないため、TensorFlowまたはtensorflow-cpuを別途インストールする必要がある。READMEはJAX基盤での利用にも触れている。

## 実行条件

- README記載の安定版導入例では、pipを更新してからtensorflowとtensorflow_probabilityをインストールする。TensorFlow 2のパッケージにはpip 19.0以上が必要と記載されている。バージョン間の依存関係はリリースノートを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの安定版手順: `python -m pip install --upgrade --user pip` を実行し、続けて `python -m pip install --upgrade --user tensorflow tensorflow_probability` を実行する。CPUのみで使う場合は `tensorflow` の代わりに `tensorflow-cpu` を使う。

## 変更履歴

- 2026-12-23: 初回登録
