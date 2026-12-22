---
name: "Marigold"
genre: "other"
url: "https://github.com/prs-eth/Marigold"
repo: "prs-eth/Marigold"
license: "Apache-2.0"
stars: 3280
language: "Python"
created: "2023-11-27"
updated: "2026-09-06"
forks: 214
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9881
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135321953854722195"]
fetched_at: "2026-12-22T17:00:58.282736+00:00"
---

# Marigold

## 出来ること

- 単眼RGB画像から密な深度マップを推定するComputer Vision手法。公式READMEは、Stable Diffusionなどの事前学習済み潜在拡散モデルを画像解析向けに適応する手法と説明している。後続版では表面法線推定や画像のintrinsic decompositionにも対応すると記載されている。

## 目的・背景

- CVPR 2024論文で提案された、拡散ベース画像生成モデルを単眼深度推定に転用する手法。READMEによると、Stable Diffusion由来のモデルを合成データでfine-tuneし、未知データへのzero-shot transferを示したと著者らは報告している。これはREADMEに記載された著者側の説明であり、独立した性能検証としては扱わない。

## 依存関係

- ローカル推論コードの依存パッケージは、リポジトリのrequirements.txtからインストールする手順。READMEに列挙された依存パッケージの詳細はこの資料本文では確認できない。

## 実行条件

- READMEが推論コードのテスト環境として挙げるのはUbuntu 22.04 LTS、Python 3.10.12、CUDA 11.7、GeForce RTX 3090。ローカルデモにはGPUとnvidia-docker2が必要と記載。WindowsではWSL2の利用を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカル開発手順：`git clone https://github.com/prs-eth/Marigold.git`、`cd Marigold`、`python -m venv venv/marigold`、`source venv/marigold/bin/activate`、`pip install -r requirements.txt`。推論スクリプトを実行する前に仮想環境を有効化する。README記載のテスト環境はUbuntu 22.04 LTS、Python 3.10.12、CUDA 11.7、GeForce RTX 3090。

## 変更履歴

- 2026-12-22: 初回登録
