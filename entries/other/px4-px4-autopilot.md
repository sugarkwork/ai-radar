---
name: "PX4 Autopilot"
genre: "other"
url: "https://github.com/PX4/PX4-Autopilot"
repo: "PX4/PX4-Autopilot"
license: "BSD-3-Clause"
stars: 13093
language: "C++"
created: "2012-08-04"
updated: "2026-11-25"
forks: 16331
open_issues: 507
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 615366
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119803446295699789"]
fetched_at: "2026-11-25T10:16:27.126290+00:00"
---

# PX4 Autopilot

> 出典の確認日時: 2026-11-25 10:15 UTC ～ 2026-11-25 10:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ドローンや無人車両向けの自動操縦スタック。マルチコプター、固定翼、VTOL、ローバーなどをサポートし、MAVLinkおよびDDS / ROS 2連携、SITLシミュレーション、ハードウェア・イン・ザ・ループ試験、飛行ログ解析のツールを備えるとREADMEに記載されています。

## 目的・背景

- READMEでは、PX4をオープンソースの自動操縦スタックと説明しています。モジュール式の構成で、カスタム構成をビルドし不要な機能を削れること、Dronecode Foundationの下で運営されることも説明されています。

## 依存関係

- シミュレーションを試すREADME記載の方法はDockerを使用します。ソースからビルドする場合のツールチェーン設定についてはDevelopment Guideを参照するよう案内されています。

## 実行条件

- READMEによると、PX4はNuttX、Linux、macOS上で動作します。Dockerを使うシミュレーション例は `docker run --rm -it -p 14550:14550/udp px4io/px4-sitl:latest` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- シミュレーションはREADME記載のDockerコマンドを実行し、QGroundControlを開きます。ソースからビルドする場合は `git clone https://github.com/PX4/PX4-Autopilot.git --recursive`、`cd PX4-Autopilot`、`make px4_sitl` の順です。

## 変更履歴

- 2026-12-05: 初回登録
