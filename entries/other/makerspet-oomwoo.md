---
name: "OOMWOO"
genre: "other"
url: "https://github.com/makerspet/oomwoo"
repo: "makerspet/oomwoo"
license: "Apache-2.0"
stars: 13519
language: "Python"
created: "2026-06-10"
updated: "2026-12-28"
forks: 847
open_issues: 6
commits_30d: 20
commit_cadence: "daily"
commits_90d: 87
size_kb: 4845
archived: false
flags: ["unverified"]
risk_notes: "実機はまだ製作可能な状態ではなく、READMEでは部品表を実機で検証した後に組立手順を公開するとしている。README記載の機能・進捗はプロジェクト側の説明で、実機での動作確認を示すものではない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125877229951263080"]
fetched_at: "2026-12-30T17:46:59.133058+00:00"
---

# OOMWOO

## 出来ること

- READMEによると、OOMWOOはRaspberry Pi、3Dプリント部品、Home Assistant、Arduino、ROS 2を使うオープンソースの家庭用ロボット掃除機プロジェクト。2D LiDARによるマッピングと自律ナビゲーション、ROS 2/Nav2、ローカル制御を目標としている。READMEはGazeboシミュレーションを現時点で実行できるとしており、シミュレーションまたは既存の対応ロボットを使ってコミュニティモジュールを開発できる。

## 目的・背景

- プロジェクトは、部品を自分で調達して組み立てる、文書化された改造可能なロボット掃除機を目指している。READMEでは通常機能にクラウド接続を必要としないことを目標としている。実機の製作はまだできず、部品表の実機検証後に組立手順を整える段階と説明されている。

## 依存関係

- READMEが挙げる構成要素はRaspberry Pi、2D LiDAR、ROS 2、Nav2、Gazebo、Home Assistant、Arduino。具体的なバージョンや全依存関係は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEはGazeboシミュレーションを現時点で実行可能としている。ROS 2/Ubuntuのインストール手順とロボット記述パッケージは別リポジトリとして案内されているが、このREADME本文だけでは対応バージョンや詳細な実行条件は確認できない。実機はまだ製作可能ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、まずGazeboシミュレーション用のoomwoo-oneと、ROS 2/Ubuntu環境の導入を参照する。貢献する場合はRFCボードからモジュールを選び、システム設計とROS 2インターフェース資料を確認して、シミュレーション上で開発する。READMEはコードとシミュレーションのモジュールを各自のリポジトリで作成し、貢献案としてリンクする手順を説明している。

## 変更履歴

- 2026-12-30: 初回登録
