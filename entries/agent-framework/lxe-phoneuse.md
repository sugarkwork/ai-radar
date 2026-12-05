---
name: "Phone Use"
genre: "agent-framework"
url: "https://github.com/lxe/phoneuse"
repo: "lxe/phoneuse"
license: "MIT"
stars: 700
language: "Python"
created: "2026-11-07"
updated: "2026-11-15"
forks: 67
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7386
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119452612592611814"]
fetched_at: "2026-11-22T13:27:50.400903+00:00"
---

# Phone Use

> 出典の確認日時: 2026-11-22 13:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- パソコン上のウィンドウにiPhone画面を表示し、本人または許可されたAIエージェントがタップ、スワイプ、スクロール、文字入力を行えます。READMEによると、脱獄やケーブルは不要で、エージェント操作前にiPhoneで確認を求める設定や、いつでも本人が操作を引き継ぐ機能があります。

## 目的・背景

- iPhoneをパソコンから操作し、Claude Code、Codexなどのエージェントにも操作を許可するためのアプリです。READMEではアルファ版とされています。

## 依存関係

- iPhoneアプリとパソコン側アプリを使います。両方を同じWi-Fiに接続する必要があります。Mac版はブリッジが必要です。ブリッジはWi-Fiに接続する小型ボードで、iPhoneのキーボードとマウスとして動作します。

## 実行条件

- Linuxはx86_64向けFlatpak、MacはmacOS 15以降のDMGが案内されています。Windowsは現時点でソースからの利用手順です。iPhoneアプリはApp Storeから入手します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- パソコン向けアプリを最新リリースから入手してインストールし、iPhoneにPhone Useアプリを入れます。両端末を同じWi-Fiに接続してパソコン側アプリを開き、案内に従ってキーボードとマウスを接続し、iPhoneアプリをペアリングして画面ミラーリングを開始します。Macではブリッジも必要です。

## 変更履歴

- 2026-12-05: 初回登録
