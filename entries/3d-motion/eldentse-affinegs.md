---
name: "AffineGS"
genre: "3d-motion"
url: "https://github.com/eldentse/AffineGS"
repo: "eldentse/AffineGS"
license: "Apache-2.0"
stars: 47
language: "Python"
created: "2026-09-30"
updated: "2026-11-14"
forks: 8
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 8486
archived: false
flags: ["unverified"]
risk_notes: "READMEではRTX 3090上の再現結果を報告している。独立した実測ではない。Depth-Anything-V2-Largeの重みはCC-BY-NC-4.0と記載されており、リポジトリ本体のApache-2.0とは別に利用条件の確認が必要。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/tokufxug/status/2120697725880762791"]
fetched_at: "2026-12-04T23:18:15.114405+00:00"
---

# AffineGS

## 出来ること

- AffineGSは、3D Gaussian Splatting（3DGS）に空間的に変化するアフィン補正を加える手法の実装です。READMEでは、MuSHRoomの6シーンを学習し、テストビューのレンダリング・深度と、抽出メッシュを評価する手順を案内しています。

## 目的・背景

- READMEによると、AffineGSはDN-SplatterとNerfstudioを基盤とします。単眼視差の事前情報にはDepth-Anything-V2（ViT-L）を使用します。NeRF-LLFFの結果再現は別リポジトリのAffineGS-LLFFで行うと説明されています。

## 依存関係

- README記載の構成はPython 3.8、PyTorch 2.1.2（CUDA 12.1版）、CUDA Toolkit 12.1、nerfstudio 1.1.3、gsplat 1.0.0、OpenCV contrib 4.13.0.92です。Depth-Anything-V2-Largeの重み（1.3 GB）は別途取得します。READMEはDN-Splatter由来のdn_splatterパッケージが既存の同名パッケージと競合するため、新しい環境を使うよう注意しています。

## 実行条件

- READMEではUbuntu、NVIDIA RTX 3090でのテストを記載しています。MuSHRoom全6シーンの再現には展開後約31 GBのデータ領域とGPUが必要で、README記載の所要時間はRTX 3090で1シーン約1.5〜2時間です。別途、Depth-Anything-V2-Large重みとMuSHRoomデータを取得します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Python 3.8のconda環境を作成し、CUDA 12.1対応PyTorchを導入、CUDA Toolkitを設定してからリポジトリを`pip install -e .`で導入します。続いて`opencv-contrib-python==4.13.0.92`とDepth-Anything-V2-Largeの重みを用意します。MuSHRoomの再現では`bash download_mushroom.sh`の後、`bash run_train_paper.sh`を実行します。

## 変更履歴

- 2026-12-04: 初回登録
