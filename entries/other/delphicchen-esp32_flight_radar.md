---
name: "ESP32 Flight Radar"
genre: "other"
url: "https://github.com/delphicchen/esp32_flight_radar"
repo: "delphicchen/esp32_flight_radar"
license: "unknown"
stars: 224
language: "C"
created: "2026-07-05"
updated: "2026-12-30"
forks: 24
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 336982
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/Chenfacai0/status/2138141782881759275"]
fetched_at: "2026-12-30T12:49:54.205371+00:00"
---

# ESP32 Flight Radar

## 出来ること

- ESPHomeで動作するデスクトップ航空機レーダー。adsb.lol、adsb.fi、airplanes.live、OpenSkyから最大40機を表示するとREADMEに記載されています。機体の詳細、ATC表示、気象レーダー、地図、時計・センサー表示、Home Assistant連携の操作画面とアラーム機能も説明されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- ESP32の画面に自宅周辺の航空機をレーダー風に表示し、天気、センサー、Home Assistant操作なども扱うデスクトップ表示器として紹介されています。

## 依存関係

- README記載: ESPHomeを使用。S3向けmainブランチはESPHome 2026.3 / LVGL 8、P4向けlvgl9ブランチはESPHome 2026.6 / LVGL 9。Home Assistantのセンサー・操作・アラームスピーカー連携には、端末のWeb UIでHA URLとHA Tokenを入力します。

## 実行条件

- READMEの対応ボード一覧では、通常の対象ボードは800×480 RGB画面など各モデル別の条件が記載されています。全ボードで8 MB以上のoctal PSRAM、GT911タッチ、16 MBフラッシュが必要とされ、JC8012P4A1とESP32-4827S043Rは別のタッチコントローラーを使います。JC8012P4A1 V2/V3はコンパイル確認のみとREADMEに記載。初回はUSB経由で書き込み、以後OTAに対応。

対応言語: READMEの利用者向け説明は英語、繁體中文、简体中文。これはREADMEの記述言語であり、表示機能の対応言語範囲を示すものではありません。（出典: https://github.com/delphicchen/esp32_flight_radar）
日本語対応: 不明。READMEの利用者向け説明に日本語の記載はありませんが、これだけでは機能の日本語非対応とは判断できません。（出典: https://github.com/delphicchen/esp32_flight_radar）

## 最短手順

- README記載のソース導入手順: `git clone https://github.com/delphicchen/esp32_flight_radar && cd esp32_flight_radar`、S3では `pip install 'esphome==2026.3.*'`、P4では `lvgl9`へ切り替えてESPHome 2026.6系を使用し、例として `tools/dev_flash.sh radar.yaml --device /dev/ttyACM0` で初回USB書き込みを行います。READMEは、共通デバイス名を使うため通常の `esphome run` では別ボード向けの古いイメージを書き込む可能性があるとして、`tools/dev_flash.sh`を案内しています。初回起動時はRadar-Setupホットスポットに接続してWi-Fiを設定し、座標と範囲を入力します。

## 変更履歴

- 2026-12-30: 初回登録
