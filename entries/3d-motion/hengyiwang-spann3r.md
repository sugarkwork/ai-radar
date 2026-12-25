---
name: "Spann3R"
genre: "3d-motion"
url: "https://github.com/HengyiWang/spann3r"
repo: "HengyiWang/spann3r"
license: "unknown"
stars: 1150
language: "Python"
created: "2024-09-11"
updated: "2025-02-25"
forks: 56
open_issues: 42
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15368
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIではライセンスが不明。READMEに素材・コードのライセンス条件は記載されていない。実機での動作およびREADME記載の評価値は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136409120886362170"]
fetched_at: "2026-12-25T17:02:08.367575+00:00"
---

# Spann3R

## 出来ること

- READMEによると、画像列を処理して逐次的に3Dシーンを再構成し、カメラパラメータ推定にも対応する。Nerfstudio向け出力を作成し、READMEではsplatfactoでの学習とレンダリング手順も案内している。v1.01のChamfer distanceはREADMEに作者報告の表として掲載されている。

## 目的・背景

- Spann3Rは空間メモリを用いる3D再構成研究のコード。READMEはDUSt3Rを基盤にしたコードであることを示し、コード、前処理パイプライン、評価スクリプトの由来として複数の研究リポジトリを挙げている。

## 依存関係

- READMEのインストール手順ではPython 3.9、CMake 3.14.0、PyTorch 2.3.0、torchvision 0.18.0、torchaudio 2.3.0、CUDA 11.8（環境に合う版を使用）、requirements.txt、Open3D開発版を指定し、RoPE用CUDAカーネルのビルドを案内している。

## 実行条件

- READMEの環境構築例はCondaとCUDAを使用する。Gradio UIについてはLinux、Windows、Intel搭載macOS向けと記載されている（macOS対応はREADME上でも疑問符付き）。必要なDUSt3RチェックポイントとSpann3Rチェックポイントを別途配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、リポジトリをcloneし、Conda環境を作成して指定依存関係を導入、RoPEのCUDA拡張をビルド、DUSt3RとSpann3Rのチェックポイントを`./checkpoints`に配置、例データを`./examples`に展開し、`python demo.py --demo_path ./examples/s00567 --kf_every 10 --vis --vis_cam`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
