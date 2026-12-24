---
name: "Telegram & WeChat Muse Bridge"
genre: "agent-framework"
url: "https://github.com/z1010223zero-pixel/telegram-muse-bridge"
repo: "z1010223zero-pixel/telegram-muse-bridge"
license: "MIT"
stars: 15
forks: 1
open_issues: 0
size_kb: 2523
language: "Python"
created: "2026-11-04"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/WillyK09174840/status/2136101347883897247"]
fetched_at: "2026-12-24T15:31:12.687476+00:00"
---

# Telegram & WeChat Muse Bridge

## 出来ること

- READMEでは、Meta Muse AIアシスタントをTelegramおよびWeChatから操作するブリッジとして説明されています。2つの構成モードがあり、VPS向けモードは複数アカウント、オンデマンド起動・停止、承認カード、ブラウザー画面の取得・ライブプレビューなどを掲げています。これらはREADMEに記載された機能説明です。

## 目的・背景

- READMEによると、Meta MuseのクラウドVMがアイドル時に停止することや、公式チャット接続ではセルフホストの複数チャネルゲートウェイを提供しないことを背景に、TelegramとWeChatからの操作経路を提供します。

## 依存関係

- READMEのVPS向け導入手順ではPython 3.10以降の標準ライブラリのみを使い、pip依存関係は不要としています。Meta Muse Gadget SDKとのペアリングが必要です。

## 実行条件

- READMEには、VM内で実行するモードと、Linux VPSまたはホームサーバーで実行するモードが記載されています。VPSモードではTelegramまたはWeChatの設定とMuseアカウントのSDKペアリングが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのVPSモード手順では、まずMuse Gadget SDKでアカウントをペアリングし、`musegadget@<account>.service`の自動起動を無効化します。その後、Python 3.10以降で`sudo python3 /opt/telegram-muse-bridge/scripts/setup.py`を実行して対話式セットアップを開始します。

## 変更履歴

- 2026-12-24: 初回登録
