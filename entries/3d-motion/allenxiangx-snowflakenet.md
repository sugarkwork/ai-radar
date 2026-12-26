---
name: "SnowflakeNet"
genre: "3d-motion"
url: "https://github.com/AllenXiangX/SnowflakeNet"
repo: "AllenXiangX/SnowflakeNet"
license: "MIT"
stars: 218
language: "Python"
created: "2021-08-07"
updated: "2024-07-22"
forks: 19
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8940
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順は掲載されているが、ここでは実行・再現性を確認していない。対応OSはREADMEに記載がない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136794175626768417"]
fetched_at: "2026-12-26T21:00:58.289719+00:00"
---

# SnowflakeNet

## 出来ること

- 点群補完を中心に、点群のオートエンコード・生成、単一画像からの再構成、点群アップサンプリングに使うコードを含むとREADMEに記載。点分割経路の可視化コードも案内されている。

## 目的・背景

- 点群の局所形状を細かく表現するため、Snowflake Point Deconvolution（SPD）で親点から子点を段階的に生成し、Skip-Transformerで前段の分割パターンを次段へ反映する設計。これらの効果やベンチマーク結果は論文著者による説明であり、独立検証ではない。

## 依存関係

- READMEの環境構築手順ではPython 3.7、PyTorch 1.7.1+cu110、torchvision 0.8.2+cu110、torchaudio 0.7.2を指定。requirements.txtと、pointnet2_ops_lib、Chamfer3D、emdの拡張機能をインストールする手順がある。

## 実行条件

- READMEはconda環境を作成し、requirements.txtを導入した後、PyTorchとCUDA 11.0向けパッケージをインストールする手順を掲載。続けて3つの拡張機能を各ディレクトリでpython setup.py installする。OSの指定はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Getting Started」に従い、Python 3.7のconda環境を作成して有効化し、requirements.txtと指定版のPyTorch系パッケージを導入する。次にmodels/pointnet2_ops_lib、loss_functions/Chamfer3D、loss_functions/emdでそれぞれpython setup.py installを実行する。事前学習済みモデルの配布先と可視化コードはREADMEに案内されている。

## 変更履歴

- 2026-12-26: 初回登録
