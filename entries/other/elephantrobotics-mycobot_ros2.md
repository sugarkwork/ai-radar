---
name: "mycobot_ros2"
genre: "other"
url: "https://github.com/elephantrobotics/mycobot_ros2"
repo: "elephantrobotics/mycobot_ros2"
license: "unknown"
stars: 142
language: "Python"
created: "2022-06-06"
updated: "2026-12-25"
forks: 60
open_issues: 2
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 69
size_kb: 210898
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できないため、コードやモデルの利用条件は不明。導入手順や対応環境の実機での動作は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137792025533600095"]
fetched_at: "2027-01-01T18:00:51.310949+00:00"
---

# mycobot_ros2

## 出来ること

- myCobot、mechArm、myPalletizerなど複数機種のURDFモデルを含むROS 2パッケージ。READMEにはポンプ、カメラフランジ、グリッパーを含むモデル例も掲載されている。

## 目的・背景

- ロボットモデルをROS 2環境で扱うためのパッケージと導入案内を提供する。

## 依存関係

- README記載の前提はPython APIライブラリ pymycobot。共通Python依存関係の導入例として install_deps.sh または requirements.txt が示され、ROS依存関係は rosdep で導入する手順がある。

## 実行条件

- README記載の対応環境はUbuntu 20.04／ROS 2 Foxy・Galactic、Ubuntu 22.04／ROS 2 Humble。機種や機器構成に応じたAtom等へのファームウェア書き込みに関する注意も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pymycobotをインストールし、利用するROS 2ディストリビューションに対応するブランチをcolconワークスペースのsrcへcloneする。READMEの例では依存関係をrosdepで導入してcolcon buildし、install/setup.bashをsourceする。

## 変更履歴

- 2027-01-01: 初回登録
