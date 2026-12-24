---
name: "roboticsgroup_gazebo_plugins"
genre: "other"
url: "https://github.com/roboticsgroup/roboticsgroup_gazebo_plugins"
repo: "roboticsgroup/roboticsgroup_gazebo_plugins"
license: "BSD-3-Clause"
stars: 96
language: "C++"
created: "2014-05-29"
updated: "2020-12-06"
forks: 49
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 38
archived: false
flags: ["unverified"]
risk_notes: "READMEはこのパッケージをdeprecatedとし、最新更新先として roboticsgroup_upatras_gazebo_plugins を案内しています。このリポジトリ自体の現行環境での動作は未確認です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133988163697680857"]
fetched_at: "2026-12-24T06:11:56.602084+00:00"
---

# roboticsgroup_gazebo_plugins

## 出来ること

- GazeboにURDF（ROS）のmimic joint機能を追加するMimicJointPluginと、Gazeboの物理エンジンでlinkを無効化するDisableLinkPluginを提供します。

## 目的・背景

- MimicJointPluginは、指定したjointとmimic jointの関係をGazeboで扱うためのModel pluginです。DisableLinkPluginは指定したlinkをGazeboの物理エンジンで無効化します。

## 依存関係

- READMEには依存パッケージや対応するGazebo／ROSのバージョンは記載されていません。

## 実行条件

- プラグイン名には `libroboticsgroup_gazebo_` の接頭辞を使います。READMEの例は `libroboticsgroup_gazebo_mimic_joint_plugin.so` です。DisableLinkPluginのlinkには有効なSDF linkを指定し、URDF linkは対象外と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- xacro／URDFにGazebo pluginを読み込みます。MimicJointPluginでは `joint` と `mimicJoint` が必須で、`multiplier` は既定値1.0、`offset` は0.0です。`hasPID` を指定するとPID制御、指定しない場合はsetAngle制御になります。DisableLinkPluginでは無効化する `link` を指定します。

## 変更履歴

- 2026-12-24: 初回登録
