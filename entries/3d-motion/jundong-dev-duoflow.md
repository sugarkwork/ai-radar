---
name: "DuoFlow"
genre: "3d-motion"
url: "https://github.com/JunDong-dev/DuoFlow"
flags: ["unverified"]
risk_notes: "READMEでは事前学習済みDuoFlow・Motion VAE・PairAccのチェックポイント配布リンクは準備中。ライセンスはGitHub API上で不明。記載の推論手順には学習済みモデル等が必要。 GitHub APIでライセンスを確認できていません。"
repo: "JunDong-dev/DuoFlow"
stars: 6
forks: 1
open_issues: 1
size_kb: 1688
language: "Python"
created: "2026-11-16"
updated: "2026-12-10"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2122985669199085595"]
fetched_at: "2026-12-23T22:12:02.937310+00:00"
---

# DuoFlow

## 出来ること

- 作者によると、発話テキスト、声の説明、動作条件を使って音声と3Dの発話随伴動作を共同生成する。Motion VAEの学習・再構成、データ前処理、二段階学習、バッチ推論の手順を収録。

## 目的・背景

- 発話と身体動作の同期および細かな制御を目的とする研究実装。MotionSpeechのキャプションに発話書き起こし、声の説明、動作条件を保持する。

## 依存関係

- PyTorch、uv、Python 3.11、espeak-ng、ffmpeg。テキスト条件付けにGemma 3 12B IT、音声処理にAudioLDM2、動作処理にMotion VAEを使用。評価にはPantoMatrix/EMAGE、SMPL-X、Whisper、WavLM、CLaM-H関連資産を用途に応じて用意する。

## 実行条件

- READMEはLinux、NVIDIA GPU、Python 3.11を指定。GPUドライバーに適合するCUDA対応PyTorchが必要。データセット、外部モデル、SMPL-X資産は別途準備する。8 GPU学習用のAccelerate設定も掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で `sudo apt-get update`、`sudo apt-get install -y espeak-ng ffmpeg`、`uv sync --python 3.11`、`source .venv/bin/activate` を実行。READMEに従いMotionSpeechと外部資産のパスを環境変数に設定する。互換Motion VAEがなければ `python scripts/train_motion_vae.py --data-root "$MOTIONSPEECH_DATA_ROOT" --split train --config configs/motion_vae.yaml --output-dir outputs/motion_vae --device cuda:0` で学習する。各splitを `scripts/preprocess.py` で前処理し、Stage 1、Stage 2の順に学習する。推論はREADMEの `scripts/infer_batch.py` の例に従い、学習済みチェックポイントとテストキャッシュを指定する。

## 変更履歴

- 2026-12-23: 初回登録
