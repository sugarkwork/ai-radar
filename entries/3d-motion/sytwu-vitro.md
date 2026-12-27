---
name: "VITRO"
genre: "3d-motion"
url: "https://github.com/Sytwu/VITRO"
repo: "Sytwu/VITRO"
license: "Apache-2.0"
stars: 21
language: "Python"
created: "2026-12-06"
updated: "2026-12-11"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 168240
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・品質改善は著者の報告で、独立検証されていない。実用上の再現性も未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131797981061943494"]
fetched_at: "2026-12-27T08:25:01.189670+00:00"
---

# VITRO

## 出来ること

- 写真から、ガラス容器や樹脂に封入された物体を屈折込みで再構成し、容器と媒体を分けた物体単体の3D Gaussiansを生成する。READMEは394 FPS、実写7対象で最良ベースライン比のChamfer距離半減、実写でRVHとRef-IDUにより霞みを約3分の2低減したと報告している。これらは著者の説明で、独立測定ではない。

## 目的・背景

- 容器越しの写真では屈折が形状に焼き込まれ、直線光線を仮定する方法では封入物体を適切に再構成しにくいという課題を扱う。READMEによるとVITROは閉じた容器内の屈折光線と媒体をモデル化し、Refracted Visual HullとRef-IDUを霞み抑制に用いる。

## 依存関係

- Linux、NVIDIA GPU、CUDA 12.8対応ドライバー、conda、uvが必要。READMEでは通常12 GB GPUメモリ、full recipeは24 GBとしている。キャプチャ準備には追加で `bash install.sh --prep` が必要。

## 実行条件

- READMEの導入手順は `git clone --single-branch https://github.com/Sytwu/VITRO && cd VITRO`、`bash install.sh`、`conda activate vitro`。学習例は `python train.py scene=synthetic/Cube-GrassPuffer output.video=true`。synthetic例はRTX 4090で約40分、controlledのfull recipeは約6時間・24 GBと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のLinux、CUDA 12.8対応NVIDIA環境、conda、uvを用意する。2. リポジトリで `bash install.sh` を実行して `vitro` 環境を作り、有効化する。3. `bash download.sh synthetic/Cube-GrassPuffer` で例データを取得する。4. `python train.py scene=synthetic/Cube-GrassPuffer output.video=true` を実行し、生成された `runs/SCENE/RECIPE/report.html` を開く。手順と所要時間はREADME記載。

## 変更履歴

- 2026-12-27: 初回登録
