---
name: "Inkling 2 Mini on RTX PRO 6000 (TensorFold)"
genre: "model-serving"
url: "https://github.com/MiaAI-Lab/Inkling-2-Mini-RTX-PRO-6000-TensorFold"
repo: "MiaAI-Lab/Inkling-2-Mini-RTX-PRO-6000-TensorFold"
license: "Apache-2.0"
stars: 16
language: "Shell"
created: "2026-11-24"
updated: "2026-11-30"
forks: 3
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 782
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者による測定結果で、独立した再測定は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2126602645125071285"]
fetched_at: "2027-01-02T14:52:25.905740+00:00"
---

# Inkling 2 Mini on RTX PRO 6000 (TensorFold)

## 出来ること

- Inkling 2 Miniを単一のNVIDIA RTX PRO 6000 Blackwell（96 GiB VRAM、sm_120）で動かし、OpenAI・Anthropic互換APIとして配信する構成。READMEはCUDAビジョン入力（PNG、JPEG、WebP）、構造化出力、tool callingも記載している。

## 目的・背景

- TensorFoldのZigエンジンとInkling 2 Mini用CUDAエンジン、追加パッチを組み合わせた配信レシピを提供する。READMEの性能表は作者が記載した測定結果であり、測定条件や設定とともに提示されている。

## 依存関係

- README記載の構成はTensorFoldの`tensorfold-native`、Inkling 2 Miniチェックポイント、既定のDFlash2ドラフトモデル、CUDA 13.3.1 runtime Ubuntu 24.04コンテナを使用する。構造化出力・tool callingには`libtfgrammar.so`を使う。

## 実行条件

- READMEの既定構成はNVIDIA RTX PRO 6000 Blackwell Workstation Edition（sm_120）1基を対象とし、GPU 0、CONTEXT=1047552、PARALLEL=3、FP8 KV cacheなどを設定する。初回起動時にモデル重みを取得し、sm_120向けイメージをビルドすると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEの手順に従って`./start.sh`を実行する。READMEでは、このコマンドが重みを取得し、初回にイメージをビルドしてサーバーを起動すると説明している。停止は`./stop.sh`。

## 変更履歴

- 2027-01-02: 初回登録
