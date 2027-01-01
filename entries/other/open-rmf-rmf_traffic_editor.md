---
name: "RMF Traffic Editor"
genre: "other"
url: "https://github.com/open-rmf/rmf_traffic_editor"
repo: "open-rmf/rmf_traffic_editor"
license: "Apache-2.0"
stars: 175
language: "C++"
created: "2019-10-30"
updated: "2026-11-23"
forks: 86
open_issues: 41
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 35409
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137807077401583784"]
fetched_at: "2027-01-01T11:51:00.455996+00:00"
---

# RMF Traffic Editor

## 出来ること

- 建物の平面図に交通パターンを注釈するGUIを提供し、保存したbuilding mapからGazeboまたはIgnition用のシミュレーションworldファイルと、ナビゲーション経路ファイルを生成できます。

## 目的・背景

- 建物の平面図をシミュレーションやナビゲーションで利用できるbuilding mapにし、RMF関連ツールや他のアプリケーションで使うためのツール群です。

## 依存関係

- ROS 2パッケージ群としてcolconでビルドします。building mapツールでworldを生成するにはPython 3のShapely、PyYAML、Requestsが必要とREADMEに記載されています。

## 実行条件

- READMEはROS 2環境での利用を前提としており、GUI起動にはinstall/setup.bashを読み込んでtraffic-editorを実行する手順を示しています。OSやROS 2の対応版はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビルド後に `source install/setup.bash` を実行して `traffic-editor` を起動します。保存済みのbuilding mapからworldを作る例は `ros2 run rmf_building_map_tools building_map_generator gazebo ${building_map_path} ${output_world_path} ${output_model_dir}`、ナビゲーション経路ファイルを作る例は `ros2 run rmf_building_map_tools building_map_generator nav ${building_map_path} ${output_nav_graphs_dir}` です。

## 変更履歴

- 2027-01-01: 初回登録
