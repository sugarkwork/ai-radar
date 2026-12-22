---
name: "RadioLib"
genre: "other"
url: "https://github.com/jgromes/RadioLib"
repo: "jgromes/RadioLib"
license: "MIT"
stars: 2695
language: "C++"
created: "2018-03-05"
updated: "2026-12-19"
forks: 617
open_issues: 14
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 174770
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135015683885088938"]
fetched_at: "2026-12-22T00:40:13.799148+00:00"
---

# RadioLib

## 出来ること

- Arduinoを標準サポートする組み込み向け無線通信ライブラリです。複数種類の無線モジュールやプロトコル、デジタルモードを共通の仕組みで扱うことを目的としています。READMEにはLoRa、FSK、BLEなどの対応モジュールや、LoRaWAN、AX.25、RTTY、Morse Code、APRSなどの対応が列挙されています。

## 目的・背景

- RadioShield用のドライバとして作られましたが、マイクロコントローラが扱える範囲で複数の無線モジュールを制御する用途にも使えると作者が説明しています。

## 依存関係

- READMEには具体的な外部依存パッケージの一覧はありません。

## 実行条件

- Arduino環境を標準でサポートし、非Arduino環境でも利用可能とREADMEにあります。対応プラットフォームにはAVR、mbed、ESP32、ESP8266、STM32、RP2040などが記載されています。ATmega328搭載ボード等はプログラム・メモリ容量が厳しく、ライブラリが利用可能領域の大半を占めるため非推奨とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは利用手順を示すWiki、FAQ、APIリファレンスへのリンクを案内しています。環境別の移植方法はREADMEからリンクされた「Porting to non-Arduino Platforms」を参照してください。

## 変更履歴

- 2026-12-22: 初回登録
