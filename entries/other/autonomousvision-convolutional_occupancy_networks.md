---
name: "Convolutional Occupancy Networks"
genre: "other"
url: "https://github.com/autonomousvision/convolutional_occupancy_networks"
repo: "autonomousvision/convolutional_occupancy_networks"
license: "MIT"
stars: 906
language: "Python"
created: "2020-07-28"
updated: "2023-07-31"
forks: 122
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11005
archived: false
flags: ["unverified"]
risk_notes: "実行環境の詳細な対応バージョンや必要な計算資源は、提示されたREADME本文からは確認できません。torch-scatterは手動インストールが必要な場合があると記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137164090510291333"]
fetched_at: "2026-12-27T16:30:39.794432+00:00"
---

# Convolutional Occupancy Networks

## 出来ること

- 点群やボクセルを入力として3Dメッシュを生成できます。READMEには、合成室内シーンとMatterport3Dのデモ、事前学習済みモデルによる生成、モデルの学習、メッシュ評価の手順があります。

## 目的・背景

- ECCV 2020 Spotlight論文「Convolutional Occupancy Networks」の実装です。READMEでは、ShapeNet、合成室内シーン、Matterport3D、ScanNetを扱うデータセットとして挙げています。

## 依存関係

- READMEはAnaconda環境の作成を案内し、`environment.yaml`を使う手順を示しています。torch-scatterは手動インストールが必要な場合があり、拡張モジュールのビルドも必要です。

## 実行条件

- README記載のデモ手順は、デモデータを取得してから`python generate.py configs/pointcloud_crop/demo_matterport.yaml`を実行します。一般のメッシュ生成は`python generate.py CONFIG.yaml`です。学習済みモデルを使う場合は、`pretrained`配下の設定ファイルを指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda env create -f environment.yaml`、`conda activate conv_onet`で環境を作成します。2. 必要に応じてtorch-scatterを手動導入し、`python setup.py build_ext --inplace`を実行します。3. `python generate.py configs/pointcloud/pretrained/room_3plane.yaml`で事前学習済みモデルを使った生成を実行します。出力先はREADMEによると`out/.../generation_pretrained`です。

## 変更履歴

- 2026-12-27: 初回登録
