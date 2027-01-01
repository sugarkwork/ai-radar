---
name: "Swarm-SLAM"
genre: "other"
url: "https://github.com/MISTLab/Swarm-SLAM"
repo: "MISTLab/Swarm-SLAM"
license: "MIT"
stars: 728
language: "Shell"
created: "2023-01-11"
updated: "2025-04-10"
forks: 83
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4675
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:28:44.450293+00:00"
---

# Swarm-SLAM

## 出来ること

- 公式READMEは、複数ロボット向けの協調SLAMシステムとして説明し、LiDAR、ステレオ、RGB-Dセンサーをサポートすると記載している。また、ロボット間ループ閉じ込みの優先順位付けにより、ロボット間通信を減らし収束を速める手法を含むと説明している。

## 目的・背景

- スワームロボティクスで重要となる、スケーラブル、柔軟、分散型、疎な協調SLAMシステムを提供することが目的とされている。

## 依存関係

- 取得手順では `python3-vcstool` をインストールし、`vcs import` で依存パッケージ群を取得する。READMEにはROS 2のカスタムメッセージ用パッケージへの言及がある。

## 実行条件

- READMEはインストール、ビルド、実行の案内として公式スタートアップ手順を参照している。README本文には対応OSや具体的なROS 2ディストリビューションの記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の取得手順: `sudo apt install python3-vcstool`、`git clone https://github.com/MISTLab/Swarm-SLAM.git`、`cd Swarm-SLAM`、`mkdir src`、`vcs import src < cslam.repos`。続けて公式スタートアップ手順に従い、インストール、ビルド、実行する。

## 変更履歴

- 2027-01-01: 初回登録
