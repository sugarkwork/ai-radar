---
name: "NoModem"
genre: "other"
url: "https://github.com/jonathanmuller/NoModem"
flags: ["unverified"]
risk_notes: "接続成功24/24回とUDP・TCP通信は作者のラボ試験報告。独立検証は未実施。送信はライセンスされた周波数を使用するため、READMEは試験ラボ限定としている。添付READMEは接続手順の冒頭で途切れており、詳細条件は確認できない。"
repo: "jonathanmuller/NoModem"
stars: 10283
forks: 1313
open_issues: 12
size_kb: 887
language: "C"
created: "2026-12-17"
updated: "2026-12-21"
archived: false
license: "AGPL-3.0"
commits_30d: 28
commits_90d: 28
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134140416534438155"]
fetched_at: "2026-12-22T13:49:56.050100+00:00"
---

# NoModem

## 出来ること

- ESP32-S3の無線機をSDRとして利用する。作者によれば、受信専用セルスキャナーは周波数、バンド、セルID、帯域幅などを表示する。SoftSIMを用いたLTE接続ではIPアドレス取得とDNS・UDP・TCP通信をラボで確認したという。20 MHzセルへの接続は実験段階。

## 目的・背景

- Wi-Fi用無線機のI/Qサンプルを利用し、srsRANの一部を使ったLTEプロトコル処理をESP32-S3上で実行する構成。SIMカードの代わりにSoftSIMプロファイルを使用する。

## 依存関係

- READMEはESP-IDF 6.1.1、esp-sdr、srsRAN、onomondo-uiccを挙げている。受信専用スキャンにはSoftSIMは不要。

## 実行条件

- ESP32-S3とUSBケーブルを使用する。ネイティブUSBがない基板ではUARTコンソール設定が必要。接続試験にはSoftSIMとラボのLTEセルを使用する。スキャン結果には位置を推定できる情報が含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの受信専用手順では、ESP-IDF環境で `cd apps/cell_scan`、`idf.py set-target esp32s3`、`idf.py build flash monitor` を実行する。UART専用基板では対象設定に `idf.py -D CONSOLE_UART=1 set-target esp32s3` を使用する。起動後に `selftest`、`scan 1` を入力する。信号確認には `lock <MHz>` を使用できる。

## 変更履歴

- 2026-12-22: 初回登録
