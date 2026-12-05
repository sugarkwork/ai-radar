---
name: "ESP32 iPhone Agent"
genre: "coding-agent"
url: "https://github.com/onehumanbeing/esp32-iphone-agent"
repo: "onehumanbeing/esp32-iphone-agent"
license: "MIT"
stars: 5293
language: "Swift"
created: "2026-10-11"
updated: "2026-11-24"
forks: 742
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20474
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2119731747751596457"]
fetched_at: "2026-11-24T07:34:50.610221+00:00"
---

# ESP32 iPhone Agent

> 出典の確認日時: 2026-11-24 07:33 UTC ～ 2026-11-24 07:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、ESP32-S3ボードがiPhoneの画面ミラーリング映像を受信し、同じiPhone上のアプリが映像をモデルに渡して操作します。USB HIDまたはBluetoothのマウス・キーボード操作に対応すると説明されています。アプリはAssistiveTouchを通じて操作し、音声はAirPlay経由でボードに転送して文字にすると記載されています。

## 目的・背景

- READMEでは、パソコン接続型のiPhoneエージェントで必要になるXcode、Developer Mode、USBペアリングなどを避け、ボードとiPhoneで動かす構成を目的として説明しています。

## 依存関係

- README記載の構成要素は、Seeed XIAO ESP32S3ボード、iOS 16.4以降のiPhone、TestFlightアプリです。操作にはAssistiveTouchを有効にする必要があります。モデル利用には無料の共有モデル回線または利用者自身のAPIキーを使う説明があります。

## 実行条件

- READMEの案内では、ボードのファームウェアはv0.2.4が必要です。Bluetoothモードはファームウェアv0.2.7として説明され、Bluetooth利用時はボードに別途電源が必要です。Wi-Fiは2.4GHzのみ対応。無料モデル回線は混雑やHTTP 503で失敗する場合があり、その際は自身のAPIキーへの切り替えが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Seeed XIAO ESP32S3を用意し、ChromeまたはEdgeでブラウザーからファームウェアを書き込み、TestFlightからアプリを入れてアプリ内の4段階の設定を行います。具体的な画面操作はREADME掲載のセットアップガイドを参照してください。

## 変更履歴

- 2026-12-05: 初回登録
