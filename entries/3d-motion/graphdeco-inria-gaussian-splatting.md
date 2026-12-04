---
name: "3D Gaussian Splatting for Real-Time Radiance Field Rendering"
genre: "3d-motion"
url: "https://github.com/graphdeco-inria/gaussian-splatting"
repo: "graphdeco-inria/gaussian-splatting"
license: "unknown"
stars: 24577
language: "Python"
created: "2023-07-04"
updated: "2025-10-17"
forks: 3516
open_issues: 722
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 80569
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できず、READMEにもライセンスの記載がない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120127582322770128"]
fetched_at: "2026-11-28T18:34:38.552137+00:00"
---

# 3D Gaussian Splatting for Real-Time Radiance Field Rendering

## 出来ること

- 複数の写真や動画から取得したシーンを3D Gaussianで表現し、最適化して新しい視点から描画するための公式実装。SfM入力からのモデル最適化、最適化過程を表示するネットワークビューア、学習済みモデルをリアルタイム描画するOpenGLビューアを備える。作者らは論文要旨で、1080pでの高品質なリアルタイム新規視点合成を報告している。

## 目的・背景

- 論文では、空間の不要な計算を避ける3D Gaussian表現、Gaussianの最適化と密度制御、可視性を考慮した描画アルゴリズムを組み合わせ、画質と学習・描画速度の両立を目指していると説明している。

## 依存関係

- 最適化にはPython環境のPyTorchとCUDA拡張を使う。READMEではConda、PyTorch拡張用のC++コンパイラ、CUDA SDK 11を案内し、既定の環境ファイルはCUDA SDK 11を前提としている。リポジトリにはサブモジュールがあるため、取得時はrecursive cloneを使う。

## 実行条件

- README記載の検証環境はWindows 10とUbuntu Linux 22.04。最適化にはCompute Capability 7.0以上のCUDA対応GPUが必要で、論文評価品質まで学習する場合の目安はVRAM 24 GB。WindowsではVisual Studio 2019を使用したと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サブモジュールを含めてリポジトリを取得し、READMEの手順に従ってConda環境を作成・有効化する。データセットを用意した後、`python train.py -s <path to COLMAP or NeRF Synthetic dataset>`を実行する。

## 変更履歴

- 2026-12-04: 初回登録
