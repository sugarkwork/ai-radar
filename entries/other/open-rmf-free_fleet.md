---
name: "Free Fleet"
genre: "other"
url: "https://github.com/open-rmf/free_fleet"
repo: "open-rmf/free_fleet"
license: "Apache-2.0"
stars: 255
language: "Python"
created: "2019-11-08"
updated: "2026-10-21"
forks: 102
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 75983
archived: false
flags: ["unverified"]
risk_notes: "READMEが明記する対応環境はUbuntu 24.04、ROS 2 Jazzyなどです。ROS 1ブリッジは名前空間機能を含むソースビルドが必要と記載されています。READMEにない環境での互換性や実用性は未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137807077401583784"]
fetched_at: "2027-01-01T11:52:36.406820+00:00"
---

# Free Fleet

## 出来ること

- Open-RMF Fleet AdapterのPython実装です。Zenohを通信層として、ロボットとフリートアダプター間でROS 2 / ROS 1メッセージを中継し、各ロボットのナビゲーションスタックへのアクセスと制御を行う構成を説明しています。

## 目的・背景

- 各ロボットのナビゲーションスタックを個別にフリートへ接続するため、Zenohブリッジとロボット名の名前空間を使う構成です。READMEには、トピックの選択やメッセージレート制限をネットワーク帯域の制約に合わせて設定できる旨が記載されています。

## 依存関係

- README記載の例では、Ubuntu 24.04、ROS 2 Jazzy、rmw-cyclonedds-cpp、ROS 2 Jazzy向けOpen-RMFバイナリ、zenoh-bridge-ros2dds 1.5.0、zenoh-bridge-ros1、Zenoh routerを使用します。Python依存としてnudged、eclipse-zenoh 1.5.0、pycdr2、rosbagsの導入例があります。

## 実行条件

- READMEはUbuntu 24.04とROS 2 Jazzyをサポート対象として挙げています。ROS 2ブリッジは対応する単体バイナリの利用を推奨し、ROS 1ブリッジは名前空間対応を得るためソースビルドが必要と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本手順は、ROS環境と依存パッケージを用意し、リポジトリをワークスペースのsrcへclone、rosdepで依存を導入してcolcon buildする流れです。その後、Zenoh routerとROSブリッジを起動し、例のfleet adapterを起動します。複数TurtleBot3のNav2シミュレーション例では、ロボット側とRMF側でROS_DOMAIN_IDを分け、設定済みZenohブリッジを介して接続します。

## 変更履歴

- 2027-01-01: 初回登録
