---
name: "SlideSLAM"
genre: "other"
url: "https://github.com/KumarRobotics/SLIDE_SLAM"
repo: "KumarRobotics/SLIDE_SLAM"
license: "BSD-3-Clause"
stars: 280
language: "C++"
created: "2024-06-18"
updated: "2026-04-18"
forks: 30
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9718
archived: false
flags: ["unverified"]
risk_notes: "READMEはmasterブランチをUbuntu 20.04／ROS Noetic版として説明し、ROS 2 Jazzy／Ubuntu 24.04版は実験的な別ブランチで、masterほど広範にテストされていないとしている。README中の処理済みデータ取得先は入力上で非公開URLとして伏せられており、取得先は確認できない。実用性能・再現性は独立確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137852627082007018"]
fetched_at: "2027-01-01T11:46:43.739930+00:00"
---

# SlideSLAM

## 出来ること

- READMEはSlideSLAMを、複数ロボットナビゲーション向けの疎・軽量・分散型メトリック・セマンティックSLAMのソースコードと説明している。処理済みrosbagを使う複数ロボットのLiDARデモ、およびRGBD／LiDARの生データ実験の案内がある。

## 目的・背景

- READMEによると、処理済みデータのデモではodometryとsemantic measurements（物体観測）を含むrosbagを使う。物体検出を含むパイプライン全体を1台の計算機上で複数ロボット分同時実行すると、計算量とメモリ負荷が大きいとしている。

## 依存関係

- ソースビルド手順ではUbuntu 20.04とROS Noeticのほか、qhull 8.0.2、GTSAM 4.0.3、指定コミットのSophus、fmt 8.0.0、ros_numpy、Pythonパッケージ群を案内している。LiDAR用のFaster-LIOとドライバ、RGBDでYOLOv8を使う場合のUltralytics 8.0.59は任意項目として記載。

## 実行条件

- READMEはmasterをROS1 Noetic／Ubuntu 20.04版と明記し、コードはUbuntu 20.04＋ROS Noeticでのみテスト済みとしている。Docker利用を推奨し、Dockerイメージを起動後にcatkinでReleaseビルドする手順を掲載。ROS 2 Jazzy／Ubuntu 24.04ポートはros2_devブランチにあり、masterほど広範にはテストされていないとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順は、Dockerイメージをpullし、ホスト側にworkspaceを作成してリポジトリをclone、run_slide_slam_docker.sh内のworkspace・コード・データディレクトリを設定してスクリプトを実行し、コンテナ内でcatkin build -DCMAKE_BUILD_TYPE=Releaseを行う流れ。デモ実行前にworkspaceのsetup.bashをsourceする。

## 変更履歴

- 2027-01-01: 初回登録
