---
name: "Dropout Forcing"
genre: "video-gen"
url: "https://github.com/Zanue/Dropout-Forcing"
repo: "Zanue/Dropout-Forcing"
license: "Apache-2.0"
stars: 9
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 57309
archived: false
flags: ["unverified"]
risk_notes: "長時間動画で顔や形状のドリフトが減るという効果は、投稿者の説明として扱う。READMEには推論時間を5・60・240秒に設定する例があるが、品質効果の独立検証結果は記載されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2136992207076773960"]
fetched_at: "2026-12-27T05:56:39.498446+00:00"
---

# Dropout Forcing

## 出来ること

- 動画生成モデルの学習と推論を行うリポジトリ。READMEには学習を600 iteration実行する既定設定と、推論時間を5・60・240秒に指定する例が掲載されている。長時間動画の見た目の安定性向上は投稿者が述べる効果で、独立検証は未確認。

## 目的・背景

- READMEは手法を「Unbiased Historical Regularization for Minute-Scale Video Generation」と説明し、Dropout Forcingの学習・推論コードと設定を公開している。

## 依存関係

- Python 3.10、Linux、ネイティブBF16対応NVIDIA GPUが必要。FlashAttentionをソースからビルドする場合は対応するCUDA toolkitとC++ compilerが必要。インストールスクリプトの既定CUDAは12.4で、CUDA 12.6用の指定例もある。

## 実行条件

- 学習は既定例で8 GPUを使用し、gradient accumulationでglobal batch 64にする。推論には学習済みcheckpointと、1行につき1 promptを記載したテキストファイルを使う。学習を省略する場合は共有Wan weightsを取得し、自分のcheckpointを指定する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneし、Python 3.10のconda環境を作成して `bash scripts/install.sh` を実行する。学習は `bash scripts/download_weights.sh train` の後、`NPROC_PER_NODE=8 bash scripts/train_dropout_forcing.sh`。推論はcheckpointとpromptファイルを指定して `bash scripts/infer_dropout_forcing.sh --checkpoint_path "$CKPT" --use_ema --data_path prompts/example.txt --seed 42 --duration 240 --inference_keep_ratio 0.5 --output_folder videos/df_240s` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
