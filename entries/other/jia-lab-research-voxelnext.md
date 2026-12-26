---
name: "VoxelNeXt"
genre: "other"
url: "https://github.com/JIA-Lab-research/VoxelNeXt"
repo: "JIA-Lab-research/VoxelNeXt"
license: "Apache-2.0"
stars: 887
language: "Python"
created: "2023-03-16"
updated: "2023-06-03"
forks: 82
open_issues: 41
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8003
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価値は作者掲載の結果であり、独立検証ではない。実行にはOpenPCDetのインストール手順とnuScenes等のデータセット準備が必要。Waymoの事前学習済みモデルはWODライセンス上公開できないとREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136711107410841622"]
fetched_at: "2026-12-26T08:18:17.543146+00:00"
---

# VoxelNeXt

## 出来ること

- LiDAR点群から3D物体検出と追跡を行う、完全疎なVoxelNet実装。READMEによると、物体を疎ボクセル特徴から直接予測し、疎特徴の密特徴マップへの変換、アンカー、中心プロキシを使わない。nuScenes、Argoverse2、Waymo、KITTI向けの設定・記述がある。

## 目的・背景

- LiDAR点群ではシーン内に空の領域が多い。READMEは、占有ボクセル特徴から直接予測することで完全疎な検出器を構成する方法として説明している。

## 依存関係

- READMEはOpenPCDetのインストール文書に従うよう案内している。また、sparse-max-pooling推論を使う場合は実装済みのspconv-plusをインストールするよう記載。NMS後処理を使う場合はspconv-plusは不要と説明している。

## 実行条件

- nuScenes、Waymo、Argoverse2のデータセット準備はOpenPCDetのGetting Started文書に従う。評価はtoolsディレクトリからscripts/dist_test.shにGPU数、設定ファイル、チェックポイントを指定して実行し、学習はscripts/dist_train.shにGPU数と設定ファイルを指定する。READMEの例はいずれも8 GPU。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得してディレクトリに移動する。2. docs/INSTALL.mdにあるOpenPCDetの手順で環境を準備する。3. 対象データセットをOpenPCDetの案内に従って準備する。4. toolsから `bash scripts/dist_test.sh 8 --cfg_file PATH_TO_CONFIG_FILE --ckpt PATH_TO_MODEL` で評価する。READMEには学習用の `bash scripts/dist_train.sh 8 --cfg_file PATH_TO_CONFIG_FILE` も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
