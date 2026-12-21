---
name: "CHAMP"
genre: "other"
url: "https://github.com/chvmp/champ"
repo: "chvmp/champ"
license: "BSD-3-Clause"
stars: 2354
language: "C++"
created: "2019-05-11"
updated: "2024-07-04"
forks: 447
open_issues: 54
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23666
archived: false
flags: ["unverified"]
risk_notes: "READMEでテスト済みとされる環境はUbuntu 16.04（ROS Kinetic）とUbuntu 18.04（ROS Melodic）。それ以外の環境での互換性は確認できない。Gazebo利用にはURDFのGazebo互換性とros_control対応などが必要。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:15:07.563822+00:00"
---

# CHAMP

## 出来ること

- 四足ロボットの開発と制御アルゴリズム開発向けのフレームワーク。READMEはROS Navigation Stackによる自律動作、ロボット設定支援ツール、事前設定済みURDF、Gazeboシミュレーション、DIY四足ロボットとの互換性を機能として挙げている。RViz歩行デモ、GazeboでのSLAMと自律ナビゲーションの手順も掲載されている。

## 目的・背景

- READMEによると、CHAMPの制御フレームワークはMIT Cheetahロボットでの動的歩行制御に関する研究を基礎としている。新しい四足ロボットの構築と制御アルゴリズム開発を支援する。

## 依存関係

- READMEの導入手順では `python-rosdep`、ROSワークスペース、catkinを使用し、`rosdep install --from-paths src --ignore-src -r -y` で依存関係を導入する。

## 実行条件

- READMEでテスト済みとされる環境はUbuntu 16.04（ROS Kinetic）およびUbuntu 18.04（ROS Melodic）。ROSワークスペースでビルドする。Gazebo利用時はURDFがGazebo互換でros_controlに対応していることなどが条件として説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ワークスペースの `src` で `git clone --recursive https://github.com/chvmp/champ` と `git clone https://github.com/chvmp/champ_teleop` を実行し、ワークスペース直下で `rosdep install --from-paths src --ignore-src -r -y`、`catkin_make`、`source <your_ws>/devel/setup.bash` を実行する。RViz歩行デモは `roslaunch champ_config bringup.launch rviz:=true` と `roslaunch champ_teleop teleop.launch`。実機設定では設定パッケージを生成してビルドし、`roslaunch <myrobot_config> bringup.launch` で起動する。

## 変更履歴

- 2026-12-21: 初回登録
