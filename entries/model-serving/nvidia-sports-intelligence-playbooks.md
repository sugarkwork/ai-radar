---
name: "NVIDIA Sports Intelligence Playbooks - AVLM"
genre: "model-serving"
url: "https://github.com/NVIDIA/sports-intelligence-playbooks"
repo: "NVIDIA/sports-intelligence-playbooks"
license: "Apache-2.0"
stars: 102
language: "Python"
created: "2026-08-13"
updated: "2026-11-03"
forks: 13
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 10246
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2122147621410398501"]
fetched_at: "2026-12-20T09:24:40.749225+00:00"
---

# NVIDIA Sports Intelligence Playbooks - AVLM

## 出来ること

- READMEでは、スポーツ映像・音声を使ったマルチモーダルモデルのデータ準備、SFT/LoRA学習、推論、評価を扱うスターターキットとして説明されています。評価にはクラス別MCQと自由回答向けLLM判定が含まれます。AutoModelとMegatron-Bridgeのレシピ、ローカルGPU向けgeneric起動例、Slurm向け起動例があります。

## 目的・背景

- 公開レシピの一般的なファインチューニング手順を、スポーツ向けの映像・音声データ、評価、分散学習・推論ワークフローにまとめたものです。READMEは、手順やスクリプトはスポーツ以外のマルチモーダル用途にも再利用できると説明しています。

## 依存関係

- READMEに記載のコンテナはAutoModel用 `nvcr.io/nvidia/nemo-automodel:26.06.00` とMegatron-Bridge用 `nvcr.io/nvidia/nemo:26.06.00` です。動画・音声のデコード用バイナリはリリースに含まれず、必要に応じて `decord` または `decord2`、`imageio-ffmpeg` などを導入すると記載されています。

## 実行条件

- READMEのDocker例はGPUを `--gpus all` で渡し、リポジトリを `/workspace` にマウントして起動します。最初は1ノード×8 GPUでgenericまたはSlurm対話ジョブを使ってスモーク実行する手順が示されています。Slurmのenroot環境ではNGCイメージを `.sqsh` に変換し、`launch_local.yaml` の `CONTAINER_IMAGE` に設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてルートディレクトリへ移動します。
2. AutoModel（HFチェックポイント）かMegatron-Bridge（Megatron形式チェックポイント）のどちらかを選びます。
3. README記載の対応コンテナを取得して起動します。例：`docker pull nvcr.io/nvidia/nemo-automodel:26.06.00`、続けてREADMEの `docker run --gpus all ...` 例を実行します。
4. 学習レシピYAMLのtrain/val JSONLパスと動画ルートを編集します。
5. `launch.yaml` を `launch_local.yaml` にコピーし、`CONTAINER_IMAGE`、`CACHE_DIR`、クラスタ設定を行います。
6. generic起動またはSlurm対話ジョブで1ノード×8 GPUのスモーク実行を行ってから、必要に応じて複数ノードの `sbatch` に進みます。

## 変更履歴

- 2026-12-20: 初回登録
