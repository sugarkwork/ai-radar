---
name: "MRS UAV System"
genre: "other"
url: "https://github.com/ctu-mrs/mrs_uav_system"
repo: "ctu-mrs/mrs_uav_system"
license: "BSD-3-Clause"
stars: 661
language: "Shell"
created: "2020-05-03"
updated: "2026-12-17"
forks: 109
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 8244
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:27:30.352746+00:00"
---

# MRS UAV System

## 出来ること

- マルチローター向けの制御、状態推定、マッピング、計画のパイプラインを含む。機体上のコンパニオンコンピューターで実行する構成を想定している。

## 目的・背景

- ロボティクス研究向けのシステムとして開発され、計画・制御・状態推定・コンピュータービジョン・追跡などの手法を実機で検証できるプラットフォームを目指す。

## 依存関係

- READMEではRobot Operating System（ROS）Jazzyを基盤としている。ネイティブ導入手順はROS Jazzy、ros-dev-tools、MRS stable PPA、ros-jazzy-mrs-uav-system-fullを使う。

## 実行条件

- README記載のネイティブ導入はUbuntu向けROS JazzyのDebパッケージを前提とする。システムはコンパニオンコンピューター上での実行を想定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのネイティブ導入手順に従い、ROS Jazzyとros-dev-toolsをインストールし、MRS stable PPAを追加してros-jazzy-mrs-uav-system-fullをインストールする。例のシミュレーションは /opt/ros/jazzy/share/mrs_multirotor_simulator/tmux/mrs_one_drone に移動して ./start.sh を実行する。

## 変更履歴

- 2027-01-01: 初回登録
