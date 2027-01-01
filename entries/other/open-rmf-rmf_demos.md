---
name: "RMF Demos"
genre: "other"
url: "https://github.com/open-rmf/rmf_demos"
repo: "open-rmf/rmf_demos"
license: "Apache-2.0"
stars: 658
language: "Python"
created: "2021-02-28"
updated: "2026-12-28"
forks: 176
open_issues: 57
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 32
size_kb: 66557
archived: false
flags: ["unverified"]
risk_notes: "READMEではUbuntu 24.04 LTS、ROS 2 Kilted、Gazebo Ionicで構築・テストしたと記載。Humble、Iron、Jazzyはコアライブラリのmainブランチでサポートされる一方、rmf_traffic_editorとrmf_simulationには各ディストリビューション用ブランチが必要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137807077401583784"]
fetched_at: "2027-01-01T11:50:49.728758+00:00"
---

# RMF Demos

## 出来ること

- Open-RMFによる異なるロボットフリート間の連携、施設内の通路・エレベーター・ドアなどの共有資源を考慮した交通管理、タスク割り当てと競合解決をデモする。ホテル、オフィス、空港、クリニック、キャンパス、研究室、製造・物流施設のシミュレーション例がある。

## 目的・背景

- Open-RMFの機能をデモし、Open-RMFを使った開発・統合の出発点を提供するリポジトリ。

## 依存関係

- README記載のシステム要件はUbuntu 24.04 LTS、ROS 2 Kilted、Gazebo Ionic。RMF-WebのクイックスタートではDockerを使う。

## 実行条件

- デモはUbuntu 24.04 LTS、ROS 2 Kilted、Gazebo Ionicで構築・テストされた。コアRMFライブラリのmainブランチはROS 2 Humble、Iron、Jazzyでもサポートされるが、rmf_traffic_editorとrmf_simulationはディストリビューション別ブランチを使う必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのインストール案内に従って環境を用意し、ワークスペースをsourceした後、例として `ros2 launch rmf_demos_gz hotel.launch.xml` を実行する。タスク例は `ros2 run rmf_demos_tasks dispatch_patrol -p restaurant L3_master_suite -n 1 --use_sim_time`。

## 変更履歴

- 2027-01-01: 初回登録
