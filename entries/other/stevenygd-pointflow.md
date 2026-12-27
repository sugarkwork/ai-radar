---
name: "PointFlow"
genre: "other"
url: "https://github.com/stevenygd/PointFlow"
repo: "stevenygd/PointFlow"
license: "MIT"
stars: 866
language: "Python"
created: "2019-04-11"
updated: "2024-08-07"
forks: 106
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 73714
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2137065952063656152"]
fetched_at: "2026-12-27T16:25:23.409802+00:00"
---

# PointFlow

## 出来ること

- PointFlowのPyTorch実装。形状の分布と、形状ごとの点の分布をモデル化し、形状の生成や、同じ形状から任意数の点をサンプリングする機能を説明している。事前学習済みモデルの評価と、飛行機カテゴリのデモ手順も掲載。性能や再構成品質に関する記述はREADME内の著者らの説明。

## 目的・背景

- 3D点群を確率的に生成・再構成する研究実装。READMEでは、2段階の分布をそれぞれ連続正規化フローで学習し、尤度計算と変分推論による学習に用いる枠組みとして説明している。

## 依存関係

- README記載の依存関係はPython 3.6、CUDA 10.0、G++またはGCC 5、PyTorch（テスト時の版は1.0.1）、torchdiffeq。学習過程の可視化にはTensorboardが任意。デモにはOpen3Dが必要。構造損失等のコンパイル用install.shは必須ではないと記載。

## 実行条件

- README記載の環境はPython 3.6とCUDA 10.0。学習スクリプトは単一GPUまたは複数GPU向け。飛行機カテゴリの単一GPU学習例ではGPUメモリ約7～8 GBと記載。学習・評価にはShapeNetCore v2の点群データが必要で、READMEは配布先とdataディレクトリへの配置手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、conda env create -f env.yaml と conda activate PointFlow で環境を用意する。必要に応じて ./install.sh を実行し、データをdataディレクトリに置く。事前学習済みモデルを用いる場合は展開後、例として CUDA_VISIBLE_DEVICES=0 ./scripts/shapenet_airplane_demo.sh を実行する。デモにはOpen3Dが必要。

## 変更履歴

- 2026-12-27: 初回登録
