---
name: "Reachy Mini"
genre: "other"
url: "https://github.com/pollen-robotics/reachy_mini"
repo: "pollen-robotics/reachy_mini"
license: "Apache-2.0"
stars: 1735
language: "Python"
created: "2025-05-13"
updated: "2026-12-21"
forks: 366
open_issues: 166
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 838001
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:33:31.252806+00:00"
---

# Reachy Mini

## 出来ること

- 公式READMEでは、Reachy MiniをハッカーやAI開発者向けのオープンソースロボットとして紹介し、Python SDKによる制御、JavaScript SDKからWebRTC経由でロボットを動かすWebアプリ、MuJoCoでのシミュレーションを案内しています。README掲載のPython例は、頭部の姿勢を指定して1秒かけて目標位置へ動かす内容です。

## 目的・背景

- ロボットの組み立てやアプリ開発を始めるための公式リポジトリです。READMEによると、Wireless版はRaspberry Pi CM4・バッテリー・Wi-Fiを備え、Lite版はPCへUSB接続する開発向け構成です。

## 依存関係

- READMEはPython SDK、JavaScript SDK、MuJoCoシミュレーションを案内しています。SDKの導入手順と各プラットフォーム固有の条件はREADMEからリンクされた公式ガイドに記載されており、添付README本文だけでは詳細な依存パッケージを確認できません。

## 実行条件

- READMEはWireless版、Lite版、ハードウェア不要のシミュレーションを案内しています。組み立てには通常2〜3時間かかるとの説明があります。詳細なOS・実行環境要件は添付README本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、利用する環境に合わせてWireless、Lite、Simulationの公式ガイドを選びます。Python SDKの場合はSDKをインストールしてロボットを起動し、README例のように `ReachyMini` をコンテキストマネージャで開いて `goto_target` に頭部姿勢を渡します。例では `create_head_pose(z=10, roll=15, degrees=True, mm=True)` と `duration=1.0` を指定しています。

## 変更履歴

- 2026-12-22: 初回登録
