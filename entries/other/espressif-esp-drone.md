---
name: "ESP-Drone"
genre: "other"
url: "https://github.com/espressif/esp-drone"
flags: ["unverified"]
risk_notes: "Height-hold/Position-holdには拡張ボードが必要。ESP32-P4は無線なしの診断用プロファイルで、P4/S31の飛行ハードウェアにはボード固有のピン設定と検証が必要。READMEは2022年12月以降のサポートを限定的としている。"
repo: "espressif/esp-drone"
stars: 2706
forks: 598
open_issues: 36
size_kb: 48187
language: "C"
created: "2020-06-22"
updated: "2026-10-26"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:48:00.222011+00:00"
---

# ESP-Drone

## 出来ること

- READMEでは、Stabilize、Height-hold、Position-holdの各モード、モバイルアプリまたはゲームパッドからのWi-Fi操作、cfclient対応、ESP-BOX-3のESP-NOWジョイスティック操作を案内している。Height-hold/Position-holdには拡張ボードが必要。

## 目的・背景

- Espressif SoC向けのオープンソースドローンソリューション。READMEでは、シンプルなハードウェアと拡張可能な構成をSTEAM教育およびプロトタイピング向けとして説明している。飛行制御コアはCrazyflieプロジェクト由来で、GPL-3.0と記載されている。

## 依存関係

- READMEが対応対象として示すESP-IDFブランチはrelease/v5.5とrelease/v6.1。ESP32-S31では6.1 preview targetが必要と記載。追加機能のHeight-hold/Position-holdには拡張ボードが必要。

## 実行条件

- 対象はEspressif SoC。ESP32-P4は無線なしの診断用プロファイルで、P4/S31の飛行ハードウェアにはボード固有のピンマップと検証が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGetting Startedガイドを案内している。READMEに示された範囲では、対応ESP-IDFブランチ（release/v5.5またはrelease/v6.1）と対象SoCを確認し、具体的なセットアップ手順は公式Getting Startedガイドを参照する。

## 変更履歴

- 2026-12-24: 初回登録
