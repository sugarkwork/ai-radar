---
name: "SparseNeuS"
genre: "3d-motion"
url: "https://github.com/xxlong0/SparseNeuS"
repo: "xxlong0/SparseNeuS"
license: "MIT"
stars: 348
language: "Python"
created: "2022-06-07"
updated: "2024-02-03"
forks: 16
open_issues: 32
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 79348
archived: false
flags: ["unverified"]
risk_notes: "README記載のデータセット、学習済み重み、依存環境を用いた実機での再現性は未確認です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137669937069994012"]
fetched_at: "2026-12-29T03:48:43.566717+00:00"
---

# SparseNeuS

## 出来ること

- 2〜3枚程度の疎な画像からニューラル表面を再構成する手法の実装です。READMEでは、汎用モデルによる再構成と、複数視点との整合性を使う追加の微調整が紹介されています。出力や品質はREADMEの説明に基づくもので、独立した実測ではありません。

## 目的・背景

- ECCV 2022論文の手法「SparseNeuS」の公開実装です。新しいシーンにも適用できる、疎な画像からのニューラル表面再構成を目的としています。

## 依存関係

- READMEのセットアップ例はPython 3.10.6のConda環境を作成し、requirements.txt、PyTorch CUDA 11.7向け追加インデックス、torchsparse 1.4.0、sparsehash、inplace-abn、tensorboardを導入します。

## 実行条件

- READMEのサンプル手順は、リポジトリ内の設定・スクリプトに加えて、利用可能なデータセットやチェックポイントを前提とします。例としてDTUの前処理済みデータセットとテストデータセットの入手先が案内されています。READMEにはOS要件の明記がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 環境をセットアップし、必要なデータと重みを用意したうえで `bash ./sample_bashs/dtu_scan118.sh` を実行します。学習は `exp_runner_generic.py` をLOD 0、続いてLOD 1の設定で実行します。微調整例では、背景除去済み画像をmaskディレクトリに置き、`exp_runner_finetune.py` にチェックポイント、ケース名、画像インデックス、near/farを指定します。

## 変更履歴

- 2026-12-29: 初回登録
