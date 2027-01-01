---
name: "ROS-Industrial industrial_core"
genre: "other"
url: "https://github.com/ros-industrial/industrial_core"
repo: "ros-industrial/industrial_core"
license: "unknown"
stars: 166
language: "C++"
created: "2013-06-04"
updated: "2024-02-02"
forks: 182
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1210
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのROS Distro Support表はMelodic列のBranchもkinetic-develと記載しているが、本文のMelodic向けビルド手順はmelodic-develを指定している。 READMEはROS KineticとMelodicのバイナリ提供を記載する一方、ROS Distro Support表ではKineticとMelodicのブランチ欄がどちらもkinetic-develとなっており、Melodic側の対応ブランチ情報に食い違いがある。README記載のコミュニティサポートはベストエフォート。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137792025533600095"]
fetched_at: "2027-01-01T18:02:01.923021+00:00"
---

# ROS-Industrial industrial_core

## 出来ること

- ROS-Industrialのコア通信パッケージ群を提供する。READMEは、このリポジトリ内の全パッケージをROS Melodic環境でビルドする例と、ROS Kinetic／Melodic向けのバイナリパッケージ提供を記載している。

## 目的・背景

- ROS-Industrialのコア機能を提供するリポジトリ。パッケージはコミュニティサポートで、保守・開発はボランティアによるベストエフォートと説明されている。

## 依存関係

- READMEのビルド手順ではROS、Catkinワークスペース、catkin_tools、rosdepを使用する。rosdep installで必要な依存関係を導入する。

## 実行条件

- README記載の例はUbuntu Bionic上のROS Melodic。ROS Kinetic／Melodic向けバイナリをDebian/Ubuntuのaptで導入できるとある。ROS Noetic／Ubuntu Focal等でのビルドも可能としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ROS MelodicをセットアップしたUbuntu環境でCatkinワークスペースを用意し、READMEの手順に従って`melodic-devel`を`src/industrial_core`へcloneする。`rosdep update`、`rosdep install --from-paths src/ --ignore-src --rosdistro melodic`を実行し、`catkin build`でビルド後、`source $HOME/catkin_ws/devel/setup.bash`で環境を有効化する。READMEはバイナリ導入例として`sudo apt install ros-melodic-industrial-core`も示す。

## 変更履歴

- 2027-01-01: 初回登録
