---
name: "INAV"
genre: "other"
url: "https://github.com/iNavFlight/inav"
repo: "iNavFlight/inav"
license: "GPL-3.0"
stars: 4370
language: "C"
created: "2015-03-13"
updated: "2026-12-23"
forks: 1995
open_issues: 534
commits_30d: 51
commit_cadence: "daily"
commits_90d: 100
size_kb: 696854
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、INAV 9.0.0以降はUBLOX GPSのProtocol version 15.00以上が必要です。STM32 F411向けはINAV 7が最後の公式リリースで、INAV 8は公式提供・テスト対象外です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:47:26.137967+00:00"
---

# INAV

## 出来ること

- 公式READMEでは、INAVは固定翼機、マルチローター、ローバー、ボートなどに使えるフライトコントローラーファームウェアと説明されています。Position Hold、Altitude Hold、Return To Home、Waypoint Missions、OSD、Blackbox記録、各種センサーおよびテレメトリー対応が掲載されています。

## 目的・背景

- ナビゲーション機能を備えたフライトコントローラー向けのオープンソースプロジェクトです。公式READMEは、飛行機やフライングウィングを含む固定翼UAVへの対応を特に挙げています。

## 依存関係

- 公式READMEは、一般的なF4、AT32、F7、H7フライトコントローラーで動作すると記載しています。機体や利用する機能に応じたハードウェア要件の詳細は公式ドキュメントを参照してください。

## 実行条件

- ファームウェアの書き込みにはINAV Configuratorを使用します。ConfiguratorはWindows、macOS、Linux向けに配布されています。STM32 F411向けはINAV 7が最後の公式リリースで、INAV 8は公式提供・テスト対象外です。また、INAV 9.0.0以降ではUBLOX GPSのProtocol version 15.00以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDownloadsからINAV ConfiguratorとINAV Firmwareを取得し、Configuratorを使って対応するフライトコントローラーへファームウェアを書き込みます。機体別の設定や手順は公式ドキュメント、Fixed Wing Guideなどを参照してください。

## 変更履歴

- 2026-12-24: 初回登録
