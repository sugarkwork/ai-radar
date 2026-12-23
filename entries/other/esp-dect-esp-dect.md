---
name: "ESP-DECT"
genre: "other"
url: "https://github.com/ESP-DECT/esp-dect"
flags: ["unverified"]
risk_notes: "READMEによると、この実験用無線機器はDECTの型式認証を受けておらず、免許が必要な周波数帯で送信する。利用前に現地の無線規制を確認すること。暗号化と複数子機の同時利用には未対応とREADMEに記載。実際の利用環境での動作や再現性は独立に確認していない。"
repo: "ESP-DECT/esp-dect"
stars: 213
forks: 16
open_issues: 2
size_kb: 226
language: "C"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "AGPL-3.0"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135385438345122228"]
fetched_at: "2026-12-23T01:29:12.149694+00:00"
---

# ESP-DECT

## 出来ること

- 公式READMEは、ESP32-S3の無線機能を使ってDECT基地局を実験的に構成し、GAP対応の子機を登録して通話する手順を掲載している。作者のステータス表では、登録、双方向音声、発着信、テスト音、インターネットラジオなどを記載。Home Assistant連携とSIPは任意機能で、SIP着信の音声など一部は実験中。暗号化と複数子機の同時利用は未対応とされる。これらはREADME上の説明であり、独立実測ではない。

## 目的・背景

- 作者は、ESP32-S3の2.4 GHz無線機能をDECT帯域の実験的な基地局として使うプロジェクトと説明。ESP側ではWi-Fiを利用できず、PC上のブリッジが通話を仮想受付、ウェブラジオ、Home Assistant Assist、SIPなどへ中継する構成。READMEは実験的で粗い部分があると注意している。

## 依存関係

- 公式README記載の基本構成は、ネイティブUSBと4 MB以上のフラッシュを備えたESP32-S3ボード、登録可能なGAPまたはCAT-iq対応DECT子機、Linux PC。PCにはPython 3、numpy、pyserial、make、Cコンパイラ、ESP-IDF 6.1以降が必要。ラジオストリームや音声機能にはffmpegも必要と記載。Home Assistant Assist、SIPアカウント、受信専用SDRは任意。

## 実行条件

- READMEで試験済みとされる構成はM5Stamp S3、Gigaset A415（GAP、EU帯域）、Linux、ESP-IDF v6.1-dev。作者は他のESP32-S3ボードやGAP子機も動作する可能性を述べる一方、ESP32およびESP32-Cシリーズは非対応と記載。アンテナや水晶の差により到達距離やクロック補正値が変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順概要：1) リポジトリをcloneし、PC側にnumpyとpyserialを入れて`make -C host test`を実行。ESP-IDF環境を読み込み、`firmware/dect_scan`で`idf.py set-target esp32s3`、`idf.py build flash`を実行する。2) 新しいボードでは`python3 host/dect_bridge.py --calibrate`でPCのNTP同期時計を使って水晶オフセットを測定する。3) `python3 host/dect_bridge.py --open --minutes 10`を起動して、子機側から登録する（README記載のPINは`0000`）。4) 通話は`python3 host/dect_bridge.py --minutes 30`でブリッジを起動し、子機から発信する。READMEは送信出力を低くし、短距離から試すよう案内している。

## 変更履歴

- 2026-12-23: 初回登録
