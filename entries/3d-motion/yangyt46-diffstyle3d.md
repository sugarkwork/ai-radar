---
name: "DiffStyle3D"
genre: "3d-motion"
url: "https://github.com/yangyt46/DiffStyle3D"
repo: "yangyt46/DiffStyle3D"
license: "unknown"
stars: 11
language: "Python"
created: "2026-05-25"
updated: "2026-06-13"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2633
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはAPI上で不明で、READMEにもライセンス条件の記載がない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135948585430905022"]
fetched_at: "2026-12-24T11:39:40.321278+00:00"
---

# DiffStyle3D

## 出来ること

- 再構成済みの3D Gaussian Splatting（3DGS）シーンとスタイル参照画像を使い、シーンの見た目をスタイライズする。READMEでは、Stable Diffusion v1.5をスタイル事前分布として使い、潜在空間で最適化すると説明している。

## 目的・背景

- READMEによると、自己注意特徴のスタイル特徴を整合させ、コンテンツ特徴の整合によって元シーンの内容を保つAttention-Aware Lossを導入する。また、幾何情報を自己注意に組み込んで複数視点間の対応を扱い、重複領域を幾何情報に基づくマスクで抑えて冗長な最適化を避ける設計。効果の独立検証は未確認。

## 依存関係

- README記載の要件はPython 3.10（必須）、CUDA 12.1（推奨）、NVIDIA GPU。3D Gaussian Splattingリポジトリを取得し、そのsubmodulesからsimple-knn、diff-gaussian-rasterization、fused-ssimをインストールする手順がある。Python依存関係はrequirements.txtからインストール。スタイル事前分布としてStable Diffusion v1.5を使い、Hugging Faceから初回実行時に取得する方法、またはローカルにダウンロードする方法が記載されている。

## 実行条件

- READMEの手順では、まずCOLMAPまたはNeRF Syntheticデータセットから3DGSシーンを再構成し、事前学習済み3DGSチェックポイントを用意する。train.shでパスを設定して実行し、source_path、model_path、start_checkpoint、style_image_path、sd_model_keyを指定する。README記載のPython・CUDA・GPU条件での実機動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、3D Gaussian SplattingとDiffStyle3Dを取得し、DiffStyle3Dのrequirements.txtと3DGSの3つのCUDA拡張をインストールする。Stable Diffusion v1.5を利用可能にし、3DGSで入力データセットを再構成する。最後にtrain.shのパスを設定してbash train.shを実行する。詳細な引数はREADMEを参照。

## 変更履歴

- 2026-12-24: 初回登録
