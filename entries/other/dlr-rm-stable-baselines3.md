---
name: "Stable Baselines3"
genre: "other"
url: "https://github.com/DLR-RM/stable-baselines3"
flags: ["unverified"]
risk_notes: "READMEは、信頼できない保存済みモデルや統計ファイルの読み込み時にpickleによって任意のコードが実行され得ると警告している。対応OSの全範囲は添付READMEからは確認できない。"
repo: "DLR-RM/stable-baselines3"
stars: 14169
forks: 2194
open_issues: 99
size_kb: 5399
language: "Python"
created: "2020-05-05"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/RealMarvelX/status/2131972591145341361"]
fetched_at: "2026-12-29T05:44:31.742326+00:00"
---

# Stable Baselines3

## 出来ること

- PyTorchで実装された強化学習アルゴリズムを利用できる。READMEには、カスタム環境・ポリシー、共通インターフェース、TensorBoard、コールバックへの対応が記載されている。CartPole環境でPPOを学習・実行する例も掲載されている。

## 目的・背景

- 研究や産業での比較・再現や、新しい手法を構築するための基盤を目指すライブラリ。READMEは利用に先立つ強化学習の知識と実践を推奨している。

## 依存関係

- PyTorch 2.8以上に対応。オプションのextraにはTensorBoard、OpenCV、ale-py、pandas、matplotlibが含まれる。

## 実行条件

- Python 3.11以上が必要。Windowsでのインストール前提条件は公式ドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install stable-baselines3`でインストールする。READMEの例ではGymnasiumのCartPole-v1環境を作成し、PPOとMlpPolicyを指定して10,000ステップ学習した後、予測した行動で環境を実行する。

## 変更履歴

- 2026-12-29: 初回登録
