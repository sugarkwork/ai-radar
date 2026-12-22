---
name: "FIRE3D"
genre: "3d-motion"
url: "https://github.com/xiahongchi/Fire3D"
flags: ["unverified"]
risk_notes: "CUDA 12.8対応ドライバーとC++コンパイラーが必要。作者は96 GB GPUで検証したと記載。最低必要VRAMは不明。DINOv3には別ライセンスが適用される。"
repo: "xiahongchi/Fire3D"
stars: 199
forks: 20
open_issues: 1
size_kb: 56620
language: "Python"
created: "2026-09-07"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134559428577796550"]
fetched_at: "2026-12-21T07:02:37.731025+00:00"
---

# FIRE3D

## 出来ること

- 単一RGB画像またはRGB動画から、物体ごとの6自由度姿勢、境界ボックス、形状、テクスチャを推定する。個別に変形・移動できるテクスチャ付きメッシュと、シーン全体のGLBを生成する。推論時の最適化は行わない。

## 目的・背景

- シミュレーションに利用できる物体単位の3Dシーン資産を画像や動画から構成する研究実装。画像特徴を共有3D点群へ投影し、物体検出と形状・材質の生成を段階的に行う。

## 依存関係

- Linux、Python 3.10、CUDA 12.8、PyTorch 2.7.1、Blender 4.5.1 LTSを参照環境とする。O-VoxelとCuMeshのCUDA拡張、DINOv3、TRELLIS.2を使用する。

## 実行条件

- CUDA対応NVIDIA GPUが必要。公開プロトコルは96 GB GPUで検証されたとREADMEに記載されている。iTHOR、Imaginarium、ScanNet++、単一画像の処理では、それぞれ公開プロトコルと対応入力を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い `git clone https://github.com/xiahongchi/Fire3D.git`、`cd Fire3D`、`bash scripts/install.sh`、`conda activate fire3d`、`bash scripts/install_blender.sh` を順に実行する。続いて `fire3d download --models` と `fire3d download --data --dataset ithor --scene-id iTHOR_FloorPlan312_physics` でモデルと例を取得する。`fire3d infer --dataset ithor --scene-id iTHOR_FloorPlan312_physics --gpu 0` で推論する。出力先は既定で `results/<dataset>/<scene-id>/`。レンダリングを省く場合は `--skip-render` を指定する。

## 変更履歴

- 2026-12-22: 初回登録
