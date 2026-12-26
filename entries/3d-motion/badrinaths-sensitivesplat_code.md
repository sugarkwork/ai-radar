---
name: "SensitiveSplat"
genre: "3d-motion"
url: "https://github.com/BadrinathS/SensitiveSplat_Code"
repo: "BadrinathS/SensitiveSplat_Code"
license: "unknown"
flags: ["unverified"]
risk_notes: "README記載の性能値は著者側の報告であり、独立実測ではありません。実行条件にはNoPoSplat環境、データセット、チェックポイント、ローカルパス設定が必要です。 GitHub APIでライセンスを確認できていません。"
stars: 0
forks: 0
open_issues: 0
size_kb: 470
language: "Python"
created: "2026-12-10"
updated: "2026-12-15"
archived: false
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133109892730814893"]
fetched_at: "2026-12-26T04:44:41.968620+00:00"
---

# SensitiveSplat

## 出来ること

- 3D Gaussian再構成で、Rendering Sensitivity Score（RSS）を使ってGaussianの寄与を評価し、保持するプリミティブ数を調整する手法の実装。READMEにはRealEstate10KとACIDでの評価、0〜70%のpruning sweep、学習と感度を使ったfine-tuningの手順が掲載されています。

## 目的・背景

- 入力ビュー数に応じてGaussian表現が増え、密なビューでは重複したGaussianがメモリ、保存容量、レンダリングコストを増やす課題に対処するものです。READMEは、シーンごとの最適化をせずに予算を調整し、self-distillationでコンパクト表現の幾何・視覚的忠実度を保つ設計だと説明しています。

## 依存関係

- README記載の環境はNoPoSplatと同じで、Python 3.10、PyTorch 2.1.2、CUDA 11.8、custom rasterizer、CroCo RoPE CUDA kernelsです。その後、このリポジトリのrequirements.txtをインストールします。

## 実行条件

- 評価にはRealEstate10KまたはACIDのデータをloader用のchunked formatに準備し、データセットとcheckpointのパスを設定します。READMEには各データセット用checkpointの配布先と、評価スクリプトの実行例があります。学習例はHydra経由で実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- NoPoSplatのセットアップ後に `pip install -r requirements.txt` を実行。データセットとcheckpointのパスを設定し、`bash run_re10k.sh` または `bash run_acid.sh` で評価します。学習は `python -m src.main +experiment=re10k`、感度を使うfine-tuningはREADME掲載の `sensitive_re10k` コマンドを使います。

## 変更履歴

- 2026-12-26: 初回登録
