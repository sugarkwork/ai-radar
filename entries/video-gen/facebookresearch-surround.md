---
name: "Surround"
genre: "video-gen"
url: "https://github.com/facebookresearch/surround"
repo: "facebookresearch/surround"
license: "unknown"
language: "Python"
created: "2026-12-09"
updated: "2026-12-17"
forks: 6
open_issues: 1
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 513422
archived: false
flags: ["unverified"]
risk_notes: "投稿者は生成動画を3Dスプラットシーンに再構築できると述べているが、添付READMEではその手順や機能を確認できない。READMEが説明するのは点群による3D条件付けと360°動画生成。 GitHub APIでライセンスを確認できていません。"
stars: 110
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Machinedelusion/status/2134774091479437567"]
fetched_at: "2026-12-21T03:41:49.090507+00:00"
---

# Surround

## 出来ること

- 複数の視点画像、カメラパス、プロンプトを入力し、カメラ経路に沿った360°動画を生成する。READMEは1920×960および2880×1440の出力チェックポイントを説明している。4ステップの自己回帰型モデルと40ステップの双方向モデルがある。

## 目的・背景

- 入力画像から再構成した点群をカメラ経路に沿ってパノラマ描画し、形状とカメラ制御の条件として使う。入力画像は外観情報を補うためモデルのprefix contextに個別にエンコードされる。

## 依存関係

- READMEの導入例はPython 3.13、ffmpeg、PyTorch（CUDA 13.0または12.8向けrequirements）、Cosmos frameworkを使用する。tools extraでMapAnythingと点群レンダラーを追加する。

## 実行条件

- 1440pチェックポイントは81フレームのクリップで約96 GBのGPUメモリが必要とREADMEにある。より小さいGPUでは960pチェックポイントを使う案内がある。チェックポイント取得にはFAIR Noncommercial Research Licenseへの同意とHugging Faceログインが必要。

対応言語: 自然言語の対応言語はREADMEに記載がなく不明。入力画像とカメラパスを扱うことは説明されているが、プロンプト言語の対応範囲は確認できない。（出典: https://github.com/facebookresearch/surround）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/facebookresearch/surround.git` と `cd surround` を実行。2. `micromamba create -n surround -c conda-forge python=3.13 ffmpeg -y`、`micromamba activate surround` で環境を作成。3. `python -m pip install -r requirements/cu130.txt`（CUDA 12.8では `requirements/cu128.txt`）と `python -m pip install -e third_party/cosmos-framework -e ".[tools]"` を実行。4. README記載の手順でHugging Faceからチェックポイントを取得。5. `python -m surround.tools.point_cloud_from_images --images demo/nyc_living/images --output work/cloud.npz` を実行し、続けて `python -m surround.generate --images demo/nyc_living/images --points work/cloud.npz --path demo/nyc_living/path.json --prompt demo/nyc_living/prompt.txt --checkpoint checkpoints/surround-bidir-1440 --output outputs/demo` を実行する。

## 変更履歴

- 2026-12-21: 初回登録
