---
name: "めもりんく君 Z"
genre: "other"
url: "https://github.com/yunkya2/x68kzmemolink"
repo: "yunkya2/x68kzmemolink"
license: "unknown"
stars: 5
language: "C"
created: "2026-11-08"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 37
commit_cadence: "daily"
commits_90d: 84
size_kb: 557
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応条件は作者の説明であり、独立した動作確認はありません。リポジトリ内の作者作成ソースコードはMITライセンスと記載されていますが、zinetd.xには第三者由来のソースコードも含まれます。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yunkya2/status/2133223631320973564"]
fetched_at: "2026-12-25T19:30:44.924091+00:00"
---

# めもりんく君 Z

## 出来ること

- X68000 Zシリーズの公式エミュレータ向けに、microSD上のディスクイメージ利用（BOOTH版）、Wi‑Fi経由のSMB共有フォルダを使うリモートドライブ（最大7台）、TCP/UDP/ICMP通信、対応版でのTLSソケット、MimicX-appとのBLE-MIDI連携を提供するとREADMEに記載されています。版によって利用できる機能が異なります。

## 目的・背景

- x68kzremotedrvの後継として、X68000 ZからmicroSDやWi‑Fiネットワーク機能を利用するためのプロジェクトです。

## 依存関係

- READMEでは、基本構成としてRaspberry Pi Pico 2 WとmicroSDスロットを組み合わせたBOOTH版を案内し、一部機能を除いてPico W／Pico 2 W単体へのファームウェア書き込みにも対応するとしています。MimicX-app連携には同アプリとのBLE-MIDI接続が記載されています。

## 実行条件

- README記載の対応対象はX68000 Z EARLY ACCESS KIT、X68000 Z PRODUCT EDITION、X68000 Z2 SUPER/XVI（X EMULATORのみ）です。X68000 Z2のHacker's EMULATORは現時点で未対応とされています。ファームウェアとX68000側ツール／ドライバは同じバージョンで使用するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、QUICKSTART.mdで接続設定を行い、各機能やコマンドの詳細はReference.mdを参照します。Pico 2 W版／Pico W版ではuf2の書き込みが必要とされています。

## 変更履歴

- 2026-12-25: 初回登録
