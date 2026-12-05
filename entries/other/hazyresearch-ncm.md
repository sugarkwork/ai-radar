---
name: "Next-Concept Modeling (NCM)"
genre: "other"
url: "https://github.com/HazyResearch/ncm"
repo: "HazyResearch/ncm"
license: "MIT"
stars: 2070
language: "Python"
created: "2026-10-11"
updated: "2026-11-25"
forks: 284
open_issues: 18
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 22
size_kb: 753
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119974836143346144"]
fetched_at: "2026-11-26T17:22:46.283124+00:00"
---

# Next-Concept Modeling (NCM)

> 出典の確認日時: 2026-11-26 17:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 階層的な離散コードを粗から細へ予測し、各階層内の位置を並列生成するテキスト生成フレームワーク。READMEにはTinyStories、XSum、WMT14独英翻訳、Sudoku、LM1B、OpenWebText向けの公開モデルと生成手順が掲載されている。

## 目的・背景

- READMEでは、強い拡散モデルと同等以上の品質を異なるタスク・データセットで達成し、9〜31倍高速に生成すると報告している。これはREADME記載の作者側の評価結果であり、独立した実測ではない。

## 依存関係

- リポジトリのrequirements.txtを使うインストール手順がある。READMEはCUDA対応のPyTorch環境を推奨している。

## 実行条件

- Python 3.10以降とCUDA対応のPyTorchインストールが推奨されている。推論の既定精度はBF16で、FP32は--precision fp32で指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: git clone https://github.com/HazyResearch/ncm.git を実行し、ncmディレクトリで pip install -r requirements.txt を実行する。TinyStoriesのチェックポイントを取得するには hf download hazyresearch/ncm-checkpoints --include "tinystories/*" --local-dir artifacts を実行し、python generate.py --config configs/generation/tinystories.yaml で生成する。

## 変更履歴

- 2026-12-05: 初回登録
