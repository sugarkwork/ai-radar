---
name: "PhoneBox"
genre: "other"
url: "https://github.com/ersinkoc/phonebox"
flags: ["unverified"]
risk_notes: "Windows版はREADME記載時点で署名待ち。SmartScreen等による警告やブロックが発生する可能性がある。"
repo: "ersinkoc/phonebox"
stars: 19638
forks: 1881
open_issues: 9
size_kb: 74075
language: "JavaScript"
created: "2026-11-07"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123398831962509481"]
fetched_at: "2026-12-25T03:22:23.083206+00:00"
---

# PhoneBox

## 出来ること

- Android端末にCPU、GPU、RAM、ネットワークなどの情報を表示し、ショートカットやメディア操作を割り当てられる。AIコーディングセッションの情報表示や、対応ツールの許可要求への応答も作者が説明している。ブラウザー上の編集画面でパネルを構成できる。

## 目的・背景

- 旧Android端末をUSBまたはWi-FiでPCと接続し、机上の監視・操作パネルとして再利用する。PC側のエージェントと端末側の全画面アプリを組み合わせる。

## 依存関係

- USB接続にはデータ通信対応ケーブル、USBデバッグ、adbが必要。Wi-Fi接続ではadb不要。リリース版のPC用エージェントには.NETが同梱されるとREADMEに記載されている。

## 実行条件

- Android 5以降が必要で、作者はAndroid 6以降を推奨。Windows、Linux、macOS向け。WindowsインストーラーはWindows 10/11 x64向け。作者によればroot権限、PhoneBoxアカウント、クラウドサービスは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式ReleasesからPC用エージェントを入手して起動する。2. Wi-Fi接続ではAPKを端末にインストールし、PC側設定で無線接続を有効化して保存・再起動する。3. Wi-Fiのペアリング画面からQRコードを読み取る。USBの場合はUSBデバッグを有効化し、接続時に端末で許可する。

## 変更履歴

- 2026-12-25: 初回登録
