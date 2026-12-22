---
name: "Keras 3"
genre: "other"
url: "https://github.com/keras-team/keras"
flags: ["unverified"]
risk_notes: "READMEは時系列予測などの用途を挙げていますが、金融リサーチ専用の機能や金融データ・売買戦略への適合性は確認できません。"
repo: "keras-team/keras"
stars: 64500
forks: 19808
open_issues: 441
size_kb: 60857
language: "Python"
created: "2015-03-28"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 99
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:44:19.019397+00:00"
---

# Keras 3

## 出来ること

- 高水準APIで深層学習モデルを構築・学習できる。公式READMEはコンピュータビジョン、自然言語処理、音声処理、時系列予測、推薦システムなどを用途として挙げている。利用できるバックエンドはJAX、TensorFlow、PyTorchと、推論専用のOpenVINO。

## 目的・背景

- 異なる深層学習バックエンド上でKerasのワークフローを利用できるフレームワーク。READMEでは、バックエンドごとの特性を活用したモデル開発や、特定フレームワークへの依存を避けることを利点として説明している。速度向上の数値はREADME中の著者側の説明であり、ここでは独立検証済みの性能として扱わない。

## 依存関係

- `keras`パッケージに加えて、選択するバックエンドのパッケージ（TensorFlow、JAX、PyTorchのいずれか）が必要。OpenVINOは推論専用バックエンドとして案内されている。

## 実行条件

- READMEはLinuxとmacOSに対応すると記載し、WindowsではWSL2の利用を推奨している。バックエンドの最低対応バージョンはTensorFlow 2.16.1、JAX 0.4.20、PyTorch 2.6.0、OpenVINO 2026.2.0。バックエンドは`KERAS_BACKEND`環境変数または`~/.keras/keras.json`で設定し、Kerasのimport前に選ぶ必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pipで`keras`をインストールし、利用するバックエンドのパッケージもインストールする。例: `pip install keras --upgrade`。バックエンドを環境変数で指定する場合は、Kerasをimportする前に`KERAS_BACKEND`を設定する。READMEの例は`export KERAS_BACKEND="jax"`。

## 変更履歴

- 2026-12-22: 初回登録
