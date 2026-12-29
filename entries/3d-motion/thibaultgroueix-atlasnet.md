---
name: "AtlasNet"
genre: "3d-motion"
url: "https://github.com/ThibaultGROUEIX/AtlasNet"
repo: "ThibaultGROUEIX/AtlasNet"
license: "MIT"
stars: 723
language: "Python"
created: "2018-01-10"
updated: "2022-10-26"
forks: 120
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9327
archived: false
flags: ["unverified"]
risk_notes: "定量結果はREADME掲載の作者報告であり、独立した再現・実機検証は未確認です。README記載の導入環境はPython 3.6、PyTorch 1.7.1、CUDA 10.1などで、現在の環境での動作は未確認です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137564480158511238"]
fetched_at: "2026-12-29T03:59:24.317617+00:00"
---

# AtlasNet

## 出来ること

- 2Dパッチ上の座標を3D表面上の点へ写像するデコーダを使い、3D形状の表面を生成する実装です。READMEにはオートエンコーダと単一画像からの形状再構成、メッシュを直接生成するフラグが記載されています。

## 目的・背景

- CVPR 2018の「AtlasNet: A Papier-Mâché Approach to Learning 3D Surface Generation」の実装です。複数のテンプレートパッチを使う構成や、ShapeNetデータを用いるデモ・学習手順がREADMEから案内されています。

## 依存関係

- README記載の導入依存はPython 3.6、PyTorch、PyMesh、CUDA 10.1、およびrequirements.txtのpip依存です。記載のインストール例ではPyTorch 1.7.1、torchvision 0.8.2、cudatoolkit 10.1を指定しています。ChamferとMetro Distanceのコンパイルは任意で、Metro DistanceにはGPL3と記載されています。

## 実行条件

- READMEの導入例はconda環境を作成して依存関係を導入する手順です。デモは`python train.py --demo`、学習例は`python train.py --shapenet13`。データは自動取得される想定ですが、Google Driveの通信制限で失敗する場合に手動取得する案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリをサブモジュール込みで取得し、Python 3.6のconda環境と指定依存関係を導入します。その後、データを所定の場所に配置して`python train.py --demo`を実行します。

## 変更履歴

- 2026-12-29: 初回登録
