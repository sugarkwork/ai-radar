---
name: "Splatter Image"
genre: "3d-motion"
url: "https://github.com/szymanowiczs/splatter-image"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立に確認していない。OS全般の対応範囲はREADMEでは不明。"
repo: "szymanowiczs/splatter-image"
stars: 1118
forks: 84
open_issues: 19
size_kb: 3087
language: "Python"
created: "2023-12-18"
updated: "2024-08-17"
archived: false
license: "BSD-3-Clause"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134521679372079118"]
fetched_at: "2026-12-21T08:57:52.235631+00:00"
---

# Splatter Image

## 出来ること

- 単一画像から3D Gaussian表現を推定する。公式READMEではオンラインデモとローカルデモ、学習済みモデルによる評価、独自モデルの学習を案内している。ローカルデモではGaussian Splattingによるループ描画を表示できると作者は説明している。

## 目的・背景

- CVPR 2024の論文「Splatter Image: Ultra-Fast Single-View 3D Reconstruction」の公式実装。READMEによるとObjaverse、ShapeNet、CO3Dを用いたモデルが公開されている。

## 依存関係

- Conda、PyTorch、requirements.txt記載のパッケージ、Gaussian Splattingのdiff-gaussian-rasterizationが必要。CO3D学習にはPyTorch3D 0.7.2を指定。

## 実行条件

- 作者が動作確認済みと記載する構成はPython 3.8、PyTorch 1.13.0、CUDA 11.6、PyTorch3D 0.7.2。実験にはNVIDIA A6000、速度測定にはV100を使用。CO3D前処理後は別のPython/PyTorch構成も利用可能と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEに従い `conda create --name splatter-image`、`conda activate splatter-image` を実行する。
2. 対応するPyTorchと必要に応じてPyTorch3Dを導入し、`pip install -r requirements.txt` を実行する。
3. Gaussian Splattingリポジトリから `pip install submodules/diff-gaussian-rasterization` でレンダラーを導入する。
4. Splatter Imageのリポジトリで `python gradio_app.py` を実行する。評価にはデータセットを準備して `python eval.py chairs` などを使用する。

## 変更履歴

- 2026-12-22: 初回登録
