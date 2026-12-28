---
name: "SeedFormer"
genre: "3d-motion"
url: "https://github.com/hrzhou2/seedformer"
repo: "hrzhou2/seedformer"
license: "unknown"
stars: 111
language: "Python"
created: "2022-07-17"
updated: "2022-08-27"
forks: 12
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2519
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された実行構成はPython 3.6.8、PyTorch 1.8.1、CUDA 10.2、numpy、open3dの1構成でのテスト。学習にはV100 GPU 2基、batch size 48と記載。現在の環境での実行性や他環境での再現性は未確認。ライセンスはGitHub取得情報でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137232040944640395"]
fetched_at: "2026-12-28T05:34:33.138717+00:00"
---

# SeedFormer

## 出来ること

- 部分点群から点群を補完するPyTorch実装。Patch Seedsが部分入力から全体構造と局所パターンの情報を捉え、Upsample Transformerが近傍の空間的・意味的関係を取り入れて点群生成を行うとREADMEで説明されている。これは著者による手法の説明で、独立した性能検証ではない。

## 目的・背景

- 部分スキャンに欠けた領域がある場合に、観測点群から形状を補完する研究実装。ECCV 2022のSeedFormer論文に対応する。

## 依存関係

- README記載: Python 3.6.8、PyTorch 1.8.1、CUDA 10.2、numpy、open3d。C++ extension modulesのコンパイルにinstall.shを実行する。

## 実行条件

- READMEでは上記の1構成でテスト済みと記載。PCN学習にはV100 GPU 2基、batch size 48が必要とされる。データセットのパス設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- requirements.txtから依存関係をインストールし、`sh install.sh`でC++拡張をコンパイルする。PCNではtrain_pcn.py内のpartial/completeデータセットパスを設定して`python3 train_pcn.py`を実行。事前学習モデルのテストは`python3 train_pcn.py --test`。ShapeNet-55/34はtrain_shapenet55.pyのデータパス等を設定し、`python3 train_shapenet55.py`または`python3 train_shapenet55.py --test`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
