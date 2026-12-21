---
name: "Spot Micro Quadruped Project"
genre: "other"
url: "https://github.com/mike4192/spotMicro"
repo: "mike4192/spotMicro"
license: "MIT"
stars: 2173
language: "C++"
created: "2020-03-31"
updated: "2026-12-07"
forks: 510
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 26200
archived: false
flags: ["unverified"]
risk_notes: "README記載の環境はUbuntu 16.04、ROS Kinetic、Raspberry Pi 3Bです。README自身が、この環境以外では動作またはコンパイルしない可能性があるとしています。記載された手順の現在の実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:13:50.300699+00:00"
---

# Spot Micro Quadruped Project

## 出来ること

- 4脚の3Dプリント製Spot Microロボット向けに、座る・立つ・姿勢変更・歩行のモーション制御コードを提供します。READMEによれば、追加コンポーネントでSLAMによるマッピングと本体搭載LiDARも扱います。

## 目的・背景

- Spot Microのオープンソースロボットを動かすためのROSノード群です。READMEに記載された構成はRaspberry Pi 3B、PCA9685サーボ制御基板、12個のサーボなどです。

## 依存関係

- README記載の環境はUbuntu 16.04とROS Kineticです。ビルドに必要となる場合がある追加ROSパッケージとしてros-kinetic-joy、ros-kinetic-rplidar-ros、ros-kinetic-hector-slamを挙げています。PC側でビルドする場合はlibi2c-devの導入も案内されています。Git submoduleの初期化手順も記載されています。

## 実行条件

- READMEはRaspberry Pi 3B上のUbuntu 16.04とROS Kineticを対象環境として示し、別環境では動作・コンパイルしない可能性があると明記しています。Raspberry Piではビルド時のメモリ不足回避として約1 GBのswap領域を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcatkinワークスペースのsrc配下に配置し、`git submodule update --init --recursive` と `git submodule update --recursive` を実行します。必要に応じてREADME記載のROSパッケージとlibi2c-devを導入し、`catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release` の後に `catkin build`（または `catkin build spot_micro_motion_cmd`）を実行します。起動はRaspberry Pi側で `roslaunch spot_micro_motion_cmd motion_cmd.launch`、ローカル側で `roslaunch spot_micro_keyboard_command keyboard_command.launch` とREADMEに記載されています。

## 変更履歴

- 2026-12-21: 初回登録
