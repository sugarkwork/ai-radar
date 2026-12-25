---
name: "MuseDive for iPhone"
genre: "agent-framework"
url: "https://github.com/notef-neighbor/musedive-iphone"
flags: ["unverified"]
risk_notes: "READMEによると画面共有中は送信・決済・削除を遮断しない。WindowsでのペアリングとIPA署名は実機未確認。SDK利用条件と音声機能の利用可否は別途確認が必要。"
repo: "notef-neighbor/musedive-iphone"
stars: 171
forks: 38
open_issues: 6
size_kb: 28102
language: "Swift"
created: "2026-12-16"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 35
commits_90d: 35
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tetumemo/status/2133525200297959793"]
fetched_at: "2026-12-25T04:52:06.477645+00:00"
---

# MuseDive for iPhone

## 出来ること

- READMEによると、MuseDiveは画面と端末上で認識したテキストをMuse VMに送る。ESP32がBluetoothのマウス・キーボードとして入力命令を受け、タップ、スワイプ、文字入力を行う。作者はiPhone 14、iOS 27.2.1で設定、メモ、App Store、日本語・絵文字入力を試したと報告している。

## 目的・背景

- MuseエージェントからiPhoneを操作するための独立したコミュニティプロジェクト。ペアリング後はiPhoneとESP32をコンピューターなしで使用でき、脱獄は不要と説明されている。画面上の情報でエージェントが誤誘導される可能性がある。

## 依存関係

- iOS 27以降のiPhone、Bluetooth LE対応ESP32（S3、C3、C6を含む）、MuseアカウントとSDKトークンが必要。初回連携にはBluetooth対応Mac・Windows PCまたは別のスマートフォンを使用する。ソースからのビルドにはMacとXcodeが必要。

## 実行条件

- 画面共有時はロックを解除し、縦向きに保持する。AssistiveTouchを有効化し、ボードとMuseアカウントをそれぞれ連携する。音声操作にはアカウントでMuse callingが利用可能であることが必要。初回は機密情報のないテスト端末を使い、操作停止時はMuseDiveのStopを押す。

対応言語: 文字入力について作者が日本語での試験を報告。他の自然言語の対応範囲は不明。（出典: https://github.com/notef-neighbor/musedive-iphone）
日本語対応: 日本語テキスト入力はiPhone 14、iOS 27.2.1で作者が試験したと報告。日本語音声認識・合成の対応は不明。（出典: https://github.com/notef-neighbor/musedive-iphone）

## 最短手順

- 1. ChromeまたはEdgeで公式インストーラーを開き、ESP32のファームウェアを書き換えてiPhoneとペアリングする。2. App StoreからMuseDiveを入れる。3. Muse PairでSDKトークンを入力し、MuseアプリのSettings → Devicesで追加する。4. MuseDiveでQRコードを読み取る。認証情報を含むため保存・共有しない。5. アプリ内の案内に従いAssistiveTouchとボードを接続する。Prepare and wait → Share Entire Screenの後、接続済みMuseクライアントから設定を変更せずBattery画面を表示するよう依頼し、確認後Stopを押す。

## 変更履歴

- 2026-12-25: 初回登録
