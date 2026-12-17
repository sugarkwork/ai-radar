---
name: "2D Gaussian Splatting for Geometrically Accurate Radiance Fields"
genre: "3d-motion"
url: "https://github.com/hbb1/2d-gaussian-splatting"
repo: "hbb1/2d-gaussian-splatting"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はRust/WebGPUの3D Gaussian Splattingエンジン「Brush」とするが、対象READMEはPythonによる「2D Gaussian Splatting」の公式実装と説明している。投稿文のRust/WebGPU対応は対象READMEで確認できない。 投稿文はRust/WebGPUのBrushを説明している一方、対象リポジトリのREADMEはPythonによる2D Gaussian Splattingの公式実装を説明している。投稿文のRust/WebGPU対応や、スマートフォン動画からカメラ姿勢・メッシュまで生成する主張は、このREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 3373
forks: 340
open_issues: 126
size_kb: 9655
language: "Python"
created: "2024-04-27"
updated: "2026-08-25"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/kenonews/status/2132991921714823341"]
fetched_at: "2026-12-17T02:41:28.039557+00:00"
---

# 2D Gaussian Splatting for Geometrically Accurate Radiance Fields

## 出来ること

- READMEによると、シーンを2Dの向き付きディスク（surfel）で表現し、微分可能なラスタライズと正則化を用いて再構成する公式実装。学習済みモデルとCOLMAPデータセットから、範囲を指定したTSDFメッシュ抽出、または空間を収縮させるunbounded TSDFメッシュ抽出を行う手順がある。

## 目的・背景

- 論文「2D Gaussian Splatting for Geometrically Accurate Radiance Fields」の実装として公開されている。READMEは、幾何再構成と新規視点合成の評価手順も案内している。

## 依存関係

- READMEの導入手順は、サブモジュールを含めてリポジトリをcloneし、environment.ymlからconda環境を作成するもの。READMEにはsurfel rasterizerのCUDA版へのリンクもある。

## 実行条件

- READMEの例はPythonスクリプト（train.py、render.py）を使用し、COLMAPまたはNeRF Synthetic形式のデータセットを入力する。OSや必要なGPUなどの詳細条件は、提示されたREADMEの記述からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：`git clone https://github.com/hbb1/2d-gaussian-splatting.git --recursive`、`conda env create --file environment.yml`、`conda activate surfel_splatting`。学習は `python train.py -s <path to COLMAP or NeRF Synthetic dataset>`。有界メッシュ抽出は `python render.py -m <path to pre-trained model> -s <path to COLMAP dataset>`、非有界メッシュ抽出は `python render.py -m <path to pre-trained model> -s <path to COLMAP dataset> --mesh_res 1024`。

## 変更履歴

- 2026-12-17: 初回登録
