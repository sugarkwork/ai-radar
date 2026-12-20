---
name: "Pomelu"
genre: "other"
url: "https://github.com/ateymoori/pomelu"
repo: "ateymoori/pomelu"
license: "Apache-2.0"
stars: 28
language: "Dart"
created: "2026-10-26"
updated: "2026-12-13"
forks: 7
open_issues: 3
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 77159
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122177873049997543"]
fetched_at: "2026-12-20T19:15:21.941586+00:00"
---

# Pomelu

## 出来ること

- Hermes Agentの各botとチャットし、回答やツールの動作状況を確認できる。質問・承認・秘密情報の入力、音声・写真・動画・ファイルの送受信に対応するとREADMEに記載。Bot Screenを使う場合はLinux gateway host側のセットアップが必要。

## 目的・背景

- Hermes Agentを自分のMac、PC、ホームサーバーまたはクラウドマシン上で動かし、Pomeluからgatewayへ接続してモバイル端末で使うためのクライアント。

## 依存関係

- Hermes Agent 0.21.5以降が必要。Androidの音声通話機能にはHermes Talkプラグインが必要とREADMEに記載。

## 実行条件

- Android 10以降、またはiOS/iPadOS 15以降。Hermes Agentを実行するコンピューターまたはサーバーでgatewayを起動し、Pomeluから接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermes Agent gatewayの認証用に`~/.hermes/.env`へ`HERMES_DASHBOARD_BASIC_AUTH_USERNAME`、`HERMES_DASHBOARD_BASIC_AUTH_PASSWORD`、`HERMES_DASHBOARD_BASIC_AUTH_SECRET`を設定する。secretは`openssl rand -base64 32`で作成できる。`hermes dashboard --host 0.0.0.0 --no-open`でgatewayを起動し、PomeluのSettingsで接続先を入力してサインインし、Test connection、Save and connectを選ぶ。

## 変更履歴

- 2026-12-20: 初回登録
