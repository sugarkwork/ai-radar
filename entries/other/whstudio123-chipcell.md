---
name: "ChipCell"
genre: "other"
url: "https://github.com/whstudio123/ChipCell"
repo: "whstudio123/ChipCell"
license: "GPL-3.0"
stars: 806
language: "C"
created: "2026-12-21"
updated: "2026-12-22"
forks: 162
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9550
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135287978616557822"]
fetched_at: "2026-12-22T09:58:35.001817+00:00"
---

# ChipCell

## 出来ること

- READMEによると、ESP32-S31 1台でLTEの無線処理、テストSIMの認証、IP通信、ローカルページの配信を行うデモです。iPhone 16とvivo S17tを使い、Wi-Fiを切ったシールド環境でLTE接続とページ読み込みを確認したと作者は記載しています。対象はBand 41、2500 MHz、5 MHz TDDです。

## 目的・背景

- 「1台のスマートフォンに1ページを読み込ませるならLTE基地局をどこまで小さくできるか」という試作です。READMEは、固定したセル構成と事前生成した波形などで処理負荷を抑える設計を説明しています。

## 依存関係

- README記載のビルド環境は、指定コミットのESP-IDFです。実機構成にはESP32-S31-Function-CoreBoard-1（N16R16）、Band 41対応端末、プログラム可能なテストUSIM、シールド環境内の2330.0または2624.6 MHzの絶縁LTEリファレンスが必要とされています。

## 実行条件

- READMEの対象はESP32-S31-Function-CoreBoard-1（N16R16）です。通常の電源投入でリファレンスセルを探索し、保存済み校正値がある場合はリファレンスがなくても送信することがあると記載されています。電波送信はテスト加入者がいなくても始まり得るため、作者は認可されたシールドラボでの使用と、USB接続前のRF封じ込め・基準信号の分離を求めています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- クリーンなプロジェクトルートで、指定ESP-IDFを有効化して次を実行します。

```sh
idf.py --preview set-target esp32s31
idf.py --preview build
```

READMEは、ファームウェアを書き込み、テストUSIMの認証情報を一度設定し、端末でテストSIMのモバイルデータを選択してWi-Fiを切る手順を案内しています。電波を扱うため、作者の警告に従い、認可されたシールド環境を用意してください。

## 変更履歴

- 2026-12-22: 初回登録
