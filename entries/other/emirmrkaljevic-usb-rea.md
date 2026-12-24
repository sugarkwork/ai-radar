---
name: "usb-rea"
genre: "other"
url: "https://github.com/emirmrkaljevic/usb-rea"
repo: "emirmrkaljevic/usb-rea"
license: "MIT"
language: "Python"
created: "2026-10-13"
updated: "2026-12-24"
archived: false
flags: ["unverified"]
risk_notes: "READMEではalpha（v0.7.27）とされている。作者は既存実装との比較やCI検証、実機キャプチャでの検証例を述べているが、記載内容は独立実測ではない。READMEも、USB IDの一致だけでは同一プロトコルの証明にならないと注意している。"
stars: 1515
forks: 161
open_issues: 0
size_kb: 3064
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mathfournity/status/2135519261363970265"]
fetched_at: "2026-12-24T09:29:06.618166+00:00"
---

# usb-rea

## 出来ること

- USBキャプチャ（pcap/pcapng）とラベル付き操作からコマンド・プロトコル構造を推定し、Wiresharkフレーム番号に紐づくMarkdownレポートとpyusbドライバーを生成する。USBPcapまたはusbmon由来のキャプチャに対応するとREADMEに記載。

## 目的・背景

- Windows専用のベンダーアプリしかない周辺機器などのUSB通信を解析し、相互運用向けのドライバー作成を支援する目的で作者が作成。READMEでは、USB IDの一致だけでは同じプロトコルを話す証明にならないと注意している。

## 依存関係

- READMEに記載された導入方法は `pip install usb-rea`。Arch Linuxでは `pipx install usb-rea` を案内している。

## 実行条件

- READMEにalpha（v0.7.27）と記載。実機キャプチャではLinux上で `sudo modprobe usbmon` を実行し、キャプチャ開始後に各操作をラベル付けする手順を掲載。WindowsでUSBPcapにより取得したキャプチャも扱えると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install usb-rea` の後、`usb-rea demo --device fan` でデモを実行できる。実機では `usb-rea capture start -o lamp.pcapng`、`usb-rea mark -m lamp.pcapng.actions.json "brightness 0%"`（設定ごとに3値以上を記録）、`usb-rea capture stop`、`usb-rea report lamp.pcapng -o report.md`、`usb-rea scaffold lamp.pcapng -o lamp_driver.py` の順に実行する例がREADMEにある。

## 変更履歴

- 2026-12-24: 初回登録
