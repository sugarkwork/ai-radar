---
name: "EGO-Planner"
genre: "other"
url: "https://github.com/ZJU-FAST-Lab/ego-planner"
repo: "ZJU-FAST-Lab/ego-planner"
license: "GPL-3.0"
stars: 2792
language: "C++"
created: "2020-05-10"
updated: "2025-03-08"
forks: 425
open_issues: 41
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55535
archived: false
flags: ["unverified"]
risk_notes: "READMEはUbuntu 16.04/18.04/20.04とROSを前提に案内し、ROS 2版はego-planner-swarmの別ブランチを参照するよう記載。READMEは後継のEGO-Swarmをより推奨している。リポジトリ情報では最終更新が2025-03-08、直近30日・90日のコミットは0件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:49:20.005851+00:00"
---

# EGO-Planner

## 出来ること

- 公式READMEでは、ESDF構築を行わない勾配ベースのクアッドローター向けローカルプランナーとして説明されている。シミュレーション実行手順があり、local_sensingはCPU版とGPU版を切り替えられる。

## 目的・背景

- READMEによると、ESDF構築を省くことで計算時間を減らす設計。READMEは計画時間を「around 1ms」と述べているが、これはリポジトリ作者の説明であり、ここでは独立実測として確認していない。

## 依存関係

- README記載の手順ではUbuntu 16.04、18.04または20.04とros-desktop-fullを前提とし、uav_simulator用にArmadillo（libarmadillo-dev）をインストールする。ビルドにはcatkin_makeを使用する。

## 実行条件

- README記載の対象環境はUbuntu 16.04/18.04/20.04とROS。CUDAを使う場合はlocal_sensingのCMakeLists.txtでENABLE_CUDAをtrueにし、使用GPUに合うarch/code flagsを設定して再ビルドする。ROS 2版についてはego-planner-swarmのros2_versionブランチを参照するようREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start手順：`sudo apt-get install libarmadillo-dev`、`git clone https://github.com/ZJU-FAST-Lab/ego-planner.git`、`cd ego-planner`、`catkin_make`、`source devel/setup.bash`、`roslaunch ego_planner simple_run.launch`。シミュレーションとRVizを個別に起動する標準手順もREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
