---
name: "Direct3D-V3"
genre: "3d-motion"
url: "https://github.com/DreamTechAI/Direct3D-V3"
repo: "DreamTechAI/Direct3D-V3"
license: "MIT"
stars: 316
language: "Python"
created: "2026-11-18"
updated: "2026-12-24"
forks: 25
open_issues: 4
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3012356
archived: false
flags: ["unverified"]
risk_notes: "READMEではデモ環境をLinux、Python 3.12、PyTorch 2.14.1、CUDA 13.0としている。DINOv3 ViT-H+は承認済みアカウントでのアクセス申請が必要。既定の画像補助経路で使うQwen-Image-2.1-Turboは研究ライセンスで、商用利用には別途許可が必要。実行・生成品質は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2123946243852554667"]
fetched_at: "2026-12-26T06:43:05.398734+00:00"
---

# Direct3D-V3

## 出来ること

- 画像と粗いメッシュを条件に、SDFボクセル領域でのlatent-free diffusion transformerを使ってメッシュを精細化する。READMEには既存のOBJ、GLB、PLYを粗いメッシュとして渡す方法、解像度512/1024/1536の段階的生成、任意のalbedoテクスチャ生成が記載されている。READMEはモデルが細部を生成すると説明しているが、品質は独立検証されていない。

## 目的・背景

- READMEによると、従来のlatent diffusionパイプラインにあるVAEのボトルネックを避け、raw SDF voxel gridを直接モデル化する。論文はREADME上でACM Transactions on Graphics (SIGGRAPH Asia 2026)掲載として示されている。

## 依存関係

- README記載の導入依存にはPyTorch、torchvision、FlashAttention 2、CUDA向けvoxelization/hole-filling拡張、VecShapeが含まれる。albedo生成には追加でxatlas、opencv-python-headless、nvdiffrast、texture_voxelizationが必要。

## 実行条件

- READMEのデモ環境はLinux、Python 3.12、PyTorch 2.14.1、CUDA 13.0、C++20コンパイラ。初回実行前にDINOv3 ViT-H+へのアクセス申請とHugging Face認証が必要。既定のCLIはVecShapeで粗いメッシュを作り、Qwen-Image-2.1-Turboでnormal mapを生成する。自前の粗いメッシュと準備済み画像を渡せばVecShapeとQwenをスキップできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従ってLinux環境にCUDA 13.0、C++20コンパイラ、Python 3.12を用意し、リポジトリをcloneして記載の依存を導入する。DINOv3へのアクセス承認後、Hugging Faceに認証し、リポジトリ直下で `python infer.py --image assets/input_imgs/6.png` を実行する。既定の出力は `output.glb`。albedo生成は追加依存の導入が必要。

## 変更履歴

- 2026-12-26: 初回登録
