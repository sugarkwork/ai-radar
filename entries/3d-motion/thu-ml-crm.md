---
name: "CRM — Convolutional Reconstruction Model"
genre: "3d-motion"
url: "https://github.com/thu-ml/CRM"
repo: "thu-ml/CRM"
flags: ["unverified"]
risk_notes: "約10秒という投稿の記述について、READMEは10秒と説明するが、GPUや計測範囲は明記していない。READMEではローカル版のUVテクスチャ処理はデモより生成時間が長いと説明されている。低メモリGPU向け推論最適化は未完了と記載。"
stars: 705
forks: 54
open_issues: 26
size_kb: 4594
language: "Python"
created: "2024-03-10"
updated: "2024-11-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133645911133724690"]
fetched_at: "2026-12-25T01:56:38.319086+00:00"
---

# CRM — Convolutional Reconstruction Model

## 出来ること

- 画像からテクスチャ付き3Dメッシュを生成する。CLIは前処理画像、生成した6視点画像とCCM、OBJ形式の3Dモデルを出力する。公式実装はUVテクスチャを使用する。著者によればHugging Faceデモは頂点色を使用し、公式実装のUV処理には追加の生成時間がかかる。多視点画像生成とCCM生成の学習スクリプトも提供する。

## 目的・背景

- 単一画像から3D形状と表面テクスチャを復元するための公式実装。READMEはCRMをフィードフォワードモデルと説明し、メッシュ生成時間を10秒と報告している。投稿にあるA800での計測範囲や内部構成の詳細は、添付READMEでは確認できない。

## 依存関係

- READMEの導入例はPython 3.9、PyTorch 1.13.0+cu117、torchvision 0.14.0+cu117、torchaudio 0.13.0、torch-scatter 2.1.1、Kaolin 0.14.0、requirements.txtを使用する。xformersとnvdiffrastの導入手順も掲載。可視化推論にはGradioを推奨する。

## 実行条件

- READMEのCLI例はCUDAデバイス0を指定する。CUDA 11.7向けパッケージを使用した導入例がある。対応OS、最低GPUメモリ、CPUのみでの実行可否はREADMEに明記されていない。入力画像が灰色背景に正しく前処理されているか確認するよう著者が案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いPython 3.9環境で指定バージョンの依存関係、xformers、nvdiffrastを導入する。リポジトリ内で `gradio app.py` を実行するか、CLIで `CUDA_VISIBLE_DEVICES="0" python run.py --inputdir "examples/kunkun.webp"` を実行する。出力されたOBJとテクスチャを確認する。

## 変更履歴

- 2026-12-25: 初回登録
