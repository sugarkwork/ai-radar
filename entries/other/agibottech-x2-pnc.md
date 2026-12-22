---
name: "AgiBot X2-PNC"
genre: "other"
url: "https://github.com/AgibotTech/X2-PNC"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。作者は安全性・回避効果・自己位置推定精度を保証していない。リポジトリ全体のライセンス審査は未完了。 GitHub APIでライセンスを確認できていません。"
repo: "AgibotTech/X2-PNC"
stars: 2
forks: 1
open_issues: 0
size_kb: 9085
language: "C++"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134126442246201434"]
fetched_at: "2026-12-22T14:36:15.786995+00:00"
---

# AgiBot X2-PNC

## 出来ること

- ROS 2 HumbleとNav2を基盤に、グローバル経路計画、局所経路追従、知覚グリッドまたはLiDAR点群による障害物回避を提供する。自己位置推定と知覚は同梱せず、外部SLAMまたはロボットの閉鎖ソース自己位置推定を利用する。

## 目的・背景

- AgiBot X2向けのナビゲーション参照実装。Nav2の到着判定、予測停止、ライフサイクルサービスの復旧処理を変更している。

## 依存関係

- AimDK 1.2、ROS 2 Humble、Nav2 Humble 1.1.18、BehaviorTree.CPP 3.8.7。Nav2の一部とBehaviorTree.CPPはビルド時に取得する。

## 実行条件

- AgiBot X2 PC2 ARM64、Ubuntu 22.04、rootless Podman、ベンダーDDS設定、agiアカウント。ファームウェアとSDKの版を合わせる。実機接続前に隔離環境で検証し、緊急時はハードウェア非常停止を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README指定のSDKを取得し、ROS Humble、aimdk_msgs、DDS設定とlocalhost/agi/aimdk-dev:devを準備する。docs/en/getting-started.mdに沿って環境とコンテナを構築する。静止状態の統合確認ではuse_cmd_vel_bridge:=falseを指定し、ナビゲーション目標を送信しない。

## 変更履歴

- 2026-12-22: 初回登録
