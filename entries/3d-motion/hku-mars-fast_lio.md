---
name: "FAST-LIO"
genre: "3d-motion"
url: "https://github.com/hku-mars/FAST_LIO"
repo: "hku-mars/FAST_LIO"
stars: 5507
forks: 1773
open_issues: 5
size_kb: 129524
language: "C++"
created: "2020-10-12"
updated: "2026-10-25"
archived: false
license: "GPL-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:03:54.582487+00:00"
---

# FAST-LIO

## 出来ること

- LiDAR点群とIMUデータを反復拡張カルマンフィルタで融合し、自己位置を推定する。FAST-LIO2は生の点群を使うスキャン対地図の推定と逐次地図構築に対応すると作者は説明している。

## 目的・背景

- 高速移動時やノイズの多い環境などでのLiDAR慣性オドメトリを目的とする。高速化や頑健性は作者の説明に基づき、実用・再現性は未確認。

## 依存関係

- READMEの要件はROS Melodic以上、PCL 1.8以上、Eigen 3.3.4以上。Livox用の手順ではlivox_ros_driverの導入と環境の読み込みが必要。

## 実行条件

- Ubuntu 16.04以上。READMEではUbuntu 18.04以上の標準PCL・Eigenで動作すると説明。LiDARとIMUの時刻同期が重要。Livoxでは点ごとの時刻を含むCustomMsgを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ROS、PCL、Eigen、livox_ros_driverを準備し、ドライバのsetup.bashを読み込む。
2. catkinワークスペースのsrcで `git clone https://github.com/hku-mars/FAST_LIO.git` を実行。
3. リポジトリ内で `git submodule update --init` を実行し、ワークスペースのルートで `catkin_make`、`source devel/setup.bash` を実行。
4. Aviaの場合は `roslaunch fast_lio mapping_avia.launch` と `roslaunch livox_ros_driver livox_lidar_msg.launch` を別端末で起動する。

## 変更履歴

- 2026-12-22: 初回登録
