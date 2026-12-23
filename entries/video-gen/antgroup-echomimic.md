---
name: "EchoMimic"
genre: "video-gen"
url: "https://github.com/antgroup/echomimic"
flags: ["unverified"]
risk_notes: "READMEのインストール例は https://github.com/BadToBest/EchoMimic を参照しており、対象URLと異なる。取得元は対象リポジトリに固定する。高速化の数値は作者報告で、独立検証は未実施。"
repo: "antgroup/echomimic"
stars: 4346
forks: 472
open_issues: 121
size_kb: 22684
language: "Python"
created: "2024-07-03"
updated: "2026-11-17"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:50:21.564065+00:00"
---

# EchoMimic

## 出来ること

- 音声や編集可能な顔ランドマークを条件として人物ポートレートをアニメーション化する。READMEには音声駆動、ランドマーク駆動、両者を組み合わせた作例がある。

## 目的・背景

- ゲームのカットシーンなどで、音声に合わせた人物の表情や顔の動きを生成する用途。対象はEchoMimic V1。V2・V3は別リポジトリ。

## 依存関係

- Python、pip、requirements.txt、ffmpeg-static、Git LFS、事前学習済み重みが必要。READMEではconda環境を推奨。重みにはEchoMimicのチェックポイント、VAE、画像変分モデル、Whisper tinyが含まれる。

## 実行条件

- 作者のテスト環境はCentOS 7.2 / Ubuntu 22.04、CUDA 11.7以上、Python 3.8 / 3.10 / 3.11。GPUはA100 80GB、RTX4090D 24GB、V100 16GB。最低必要VRAMは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象リポジトリを取得して移動する。2. `conda create -n echomimic python=3.8`、`conda activate echomimic`。3. `pip install -r requirements.txt`。4. README指定のffmpeg-staticを展開し、`export FFMPEG_PATH=/path/to/ffmpeg-4.4-amd64-static` を設定。5. `git lfs install`、`git clone https://huggingface.co/BadToBest/EchoMimic pretrained_weights`。推論コマンドは取得済みREADMEの範囲では確認できない。

## 変更履歴

- 2026-12-23: 初回登録
