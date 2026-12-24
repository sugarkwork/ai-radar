---
name: "ROS-Industrial Motoman"
genre: "3d-motion"
url: "https://github.com/ros-industrial/motoman"
repo: "ros-industrial/motoman"
license: "unknown"
stars: 173
language: "C++"
created: "2013-06-12"
updated: "2025-09-05"
forks: 205
open_issues: 51
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 91283
archived: false
flags: ["unverified"]
risk_notes: "元投稿はSCARA向けプロジェクトとして紹介しているが、このリポジトリがSCARAロボットを対象にする根拠はREADMEで確認できない。ROS 2対応を示す候補ではなく、READMEはROS 2版としてYaskawa-Global/motoros2を案内している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133988163697680857"]
fetched_at: "2026-12-24T06:06:45.010236+00:00"
---

# ROS-Industrial Motoman

## 出来ること

- READMEによると、このリポジトリはROS-IndustrialのMotomanメタパッケージで、ROS 1版MotoROSを収録する。ROS-IndustrialロボットサポートパッケージとMoveIt設定パッケージの利用方法は、READMEが案内するROS wiki資料を参照する。

## 目的・背景

- Motoman向けROS-Industrialパッケージをまとめて提供する。READMEはROS 2サポートを別リポジトリに案内しており、このリポジトリはROS 1版としている。

## 依存関係

- READMEのビルド手順ではCatkin workspace、catkin_tools（推奨）、rosdepを使用する。必要な依存パッケージはrosdep installで導入する。

## 実行条件

- READMEはUbuntu Xenial/ROS Kinetic、Ubuntu Bionic/ROS Melodic、Ubuntu Focal/ROS Noeticでのビルドを例示し、異なるROS版でも多くの場合ビルド可能としている。kinetic-develの例ではROS Kinetic環境を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Catkin workspaceを作成し、READMEの例に従ってkinetic-develブランチをsrc/motomanへcloneする。rosdep update後、rosdep install --from-paths src/ --ignore-src --rosdistro kineticを実行し、catkin buildでビルドする。最後にdevel/setup.bashをsourceしてworkspaceを有効化する。ROS版に合わせてブランチ名と--rosdistroを変更する。

## 変更履歴

- 2026-12-24: 初回登録
