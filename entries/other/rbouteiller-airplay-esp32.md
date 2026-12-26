---
name: "airplay-esp32"
genre: "other"
url: "https://github.com/rbouteiller/airplay-esp32"
repo: "rbouteiller/airplay-esp32"
license: "GPL-3.0"
stars: 819
language: "C"
created: "2026-01-22"
updated: "2026-12-24"
forks: 159
open_issues: 30
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 19525
archived: false
flags: ["unverified"]
risk_notes: "READMEは将来のiOS/macOSでの動作を保証していないと明記。投稿にある約10ドルという費用や、特定の既存スピーカーとの動作は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132434174992699444"]
fetched_at: "2026-12-26T19:04:13.265982+00:00"
---

# airplay-esp32

## 出来ること

- ESP32系ボードをAirPlay 2受信機として使い、アンプまたはアクティブスピーカーへ音声を出力するファームウェア。READMEではAirPlay 2、ALAC/AACデコード、複数部屋での同期再生、Bluetooth A2DP、Web設定、OTA更新などを機能として挙げている。音声専用で、1ボードにつき1スピーカー、良好なWi-Fi環境が必要と記載。

## 目的・背景

- 安価なESP32ボードをワイヤレスAirPlay 2スピーカー受信機として使い、既存のアンプやアクティブスピーカーへ接続するプロジェクト。

## 依存関係

- READMEに記載されたビルド手順はPlatformIOを使い、リポジトリをrecursive cloneしてから実行する。ファームウェアはESP-IDF v6.1以降のバッジを掲示。ブラウザーからの書き込み方法も案内されている。

## 実行条件

- README記載の対応チップはESP32、ESP32-S2、ESP32-S3、ESP32-C5。音声出力先と良好なWi-Fi信号が必要。Bluetooth A2DPはESP32系ボード向けと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内ではブラウザーインストーラーが最短。ソースから構築する場合は `git clone --recursive https://github.com/rbouteiller/airplay-esp32`、`cd airplay-esp32`、`pio run -e esp32s3 -t upload`、続けてWeb UIを書き込むため `pio run -e esp32s3 -t uploadfs` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
