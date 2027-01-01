---
name: "Open-RMF (Robotics Middleware Framework)"
genre: "other"
url: "https://github.com/open-rmf/rmf"
repo: "open-rmf/rmf"
license: "Apache-2.0"
stars: 481
language: "Python"
created: "2021-02-25"
updated: "2026-11-12"
forks: 95
open_issues: 63
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1049
archived: false
flags: ["unverified"]
risk_notes: "README本文が「Integrating with RMF」の途中で途切れているため、連携方法の詳細は確認できていない。投稿内の自律配送・倉庫・スマートビルでの用途は投稿者の説明であり、この資料だけでは個別環境での実用性を確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137807077401583784"]
fetched_at: "2027-01-01T11:50:27.409938+00:00"
---

# Open-RMF (Robotics Middleware Framework)

## 出来ること

- ROS 2上で複数 fleet のロボットを管理するプラットフォーム。READMEはROS 2ディストリビューション向けのバイナリ導入とソースビルド、rmf_demosを使うシミュレーション例を案内している。

## 目的・背景

- Open-RMFは複数 fleet のロボット管理を目的とする。元投稿者は自律配送ロボット、倉庫、スマートビルでの利用例を挙げているが、個別用途の実用性はこのREADMEでは検証されていない。

## 依存関係

- ROS 2と各パッケージの依存関係が必要。READMEはros-dev-tools、rosdep、colcon mixinをセットアップに挙げ、ソースビルドではvcs、clang、lldを案内している。

## 実行条件

- README記載の対応ROS 2ディストリビューションはHumble、Jazzy、Kilted、Rolling。主な対応環境はUbuntu向けDebianパッケージで、RHEL/Fedora向けRPMも一部あり、amd64とaarch64を対象とする。導入手順はUbuntuを想定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ubuntuで対応するROS 2を先に導入し、`sudo apt update && sudo apt install ros-dev-tools -y`、`sudo rosdep init`（初回のみ）、`rosdep update`を実行する。次に`sudo apt update && sudo apt install ros-<distro>-rmf-dev`でバイナリを導入する。シミュレーションはREADMEが案内するrmf_demosの手順を参照。

## 変更履歴

- 2027-01-01: 初回登録
