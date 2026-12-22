---
name: "NVIDIA PhysicsNeMo"
genre: "other"
url: "https://github.com/NVIDIA/physicsnemo"
flags: ["unverified"]
risk_notes: "個別レシピの追加依存関係、GPU要件、性能は添付READMEの取得範囲では確定できない。"
repo: "NVIDIA/physicsnemo"
stars: 4354
forks: 923
open_issues: 162
size_kb: 379788
language: "Python"
created: "2023-01-26"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 85
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134531744816640125"]
fetched_at: "2026-12-21T08:07:46.469033+00:00"
---

# NVIDIA PhysicsNeMo

## 出来ること

- PyTorchベースの物理機械学習フレームワーク。READMEでは格子、メッシュ、点群、グラフを扱う構成要素と学習レシピを紹介する。空力、気象、構造力学などの例がある。

## 目的・背景

- 科学・工学向けモデルの構築と学習を目的とする。READMEによれば、ShardTensorによる単一サンプルの複数GPUへの分割と、PyTorchのDDPやFSDP2を利用できる。

## 依存関係

- PyTorchベース。READMEのインストール例はCUDA 13向けの追加依存を指定する。CUDA 12や基本インストールなどの選択肢にも言及している。

## 実行条件

- 例示コマンドはCUDA 13向け。OS、Pythonバージョン、GPUメモリの最低要件は取得範囲では不明。性能はレシピや入力に依存し、独立実測は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `pip install "nvidia-physicsnemo[cu13]"` を実行する。用途に応じてREADMEの Explore Recipes から該当レシピを選ぶ。

## 変更履歴

- 2026-12-22: 初回登録
