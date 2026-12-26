---
name: "GaussianAnything"
genre: "3d-motion"
url: "https://github.com/NIRVANALAN/GaussianAnything"
repo: "NIRVANALAN/GaussianAnything"
license: "unknown"
stars: 410
language: "Python"
created: "2024-11-12"
updated: "2025-05-20"
forks: 20
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 78389
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できないため、利用条件は不明。作者らが報告する機能・実験結果であり、独立した実機検証を示すものではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136786604039811458"]
fetched_at: "2026-12-26T21:02:43.169428+00:00"
---

# GaussianAnything

## 出来ること

- READMEによると、点群・キャプション・単一または複数視点画像を条件にした3D生成を扱い、画像からの生成用Gradioデモを提供。出力はsurfel Gaussiansで、READMEには色付き点群とTSDFメッシュの書き出し手順もある。これらはREADMEに記載された機能で、独立検証済みという意味ではない。

## 目的・背景

-  posed RGB・depth・normalの複数視点レンダリングを入力するVAEで、3D形状情報を保つ点群構造の潜在表現を学習し、カスケード型潜在拡散モデルで形状とテクスチャの分離を扱う構成。手法の説明と効果は公式READMEの記述に基づく。

## 依存関係

- READMEのセットアップ手順ではPython 3.10のconda環境を作成し、requirements.txt、PyTorch3D（stable）、diff-surfel-rasterization、simple-knnをインストールする。

## 実行条件

- READMEではGradioをローカル起動するコマンドとして `python scripts/gradio_app_cascaded.py` を案内し、V100 32GiB GPUでテストしたと記載。チェックポイントはHugging Faceから自動ロードされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `conda create -n ga python=3.10`、`conda activate ga`、`pip install -r requirements.txt`、PyTorch3D stableと2DGS依存関係をインストール。その後 `python scripts/gradio_app_cascaded.py` でローカルGradioを起動する。画像からの2段階生成では `shell_scripts/release/inference/i23d/i23d-stage1.sh` を実行して点群を生成し、出力先をstage 2の設定に指定して `shell_scripts/release/inference/i23d/i23d-stage2.sh` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
