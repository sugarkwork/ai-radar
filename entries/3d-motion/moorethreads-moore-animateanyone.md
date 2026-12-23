---
name: "Moore-AnimateAnyone"
genre: "3d-motion"
url: "https://github.com/MooreThreads/Moore-AnimateAnyone"
flags: ["unverified"]
risk_notes: "音声駆動の人物動画生成はREADMEの計画項目。顔の動作転写の学習スクリプトも未リリースと記載。日本語を含む自然言語の対応範囲は不明。"
repo: "MooreThreads/Moore-AnimateAnyone"
stars: 3521
forks: 296
open_issues: 109
size_kb: 14429
language: "Python"
created: "2024-01-12"
updated: "2024-05-31"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:49:28.304836+00:00"
---

# Moore-AnimateAnyone

## 出来ること

- 作者によると、参照画像とポーズ動画から人物アニメーションを生成できる。顔の動作転写では、駆動動画の顔ランドマークを使い、参照画像の人物性を維持しながら頭部や口の動きを制御する。背景の乱れ、画像とキーポイントの尺度不一致、静止場面でのちらつきや揺れが生じ得ると作者は報告している。

## 目的・背景

- AnimateAnyoneの再実装。作者は元論文の結果に近づけるため、独自の手法を一部採用していると説明している。

## 依存関係

- requirements.txtのパッケージ、顔ランドマーク抽出用のOpenSeeFace、Stable Diffusion v1.5、sd-vae-ft-mse、image_encoder、DWPoseの重みがREADMEに記載されている。用途に応じてAnimateAnyoneまたは顔の動作転写用の学習済み重みを配置する。

## 実行条件

- READMEはPython 3.10以上、CUDA 11.7を推奨。重みはpretrained_weights以下に配置する。既存の基盤モデルのパスは設定ファイルで指定できる。必要なGPUメモリ量は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのルートで `pip install -r requirements.txt` を実行し、READMEに従ってOpenSeeFaceを取得する。
2. `python tools/download_weights.py` で重みを取得するか、READMEの配置例に従って手動で配置する。
3. `configs/prompts/animation.yaml` に参照画像とポーズ動画を設定する。元動画からポーズ動画を作る場合は `python tools/vid2pose.py --video_path /path/to/your/video.mp4` を使用する。
4. `python -m scripts.pose2vid --config ./configs/prompts/animation.yaml -W 512 -H 784 -L 64` を実行する。
顔の動作転写には `python -m scripts.lmks2vid --config ./configs/prompts/inference_reenact.yaml --driving_video_path YOUR_OWN_DRIVING_VIDEO_PATH --source_image_path YOUR_OWN_SOURCE_IMAGE_PATH` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
