---
name: "muse-feishu-bridge"
genre: "mcp-server"
url: "https://github.com/caichengle666/muse-feishu-bridge"
repo: "caichengle666/muse-feishu-bridge"
license: "MIT"
stars: 8
language: "TypeScript"
created: "2026-10-10"
updated: "2026-11-06"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 79
size_kb: 707
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138305361358606712"]
fetched_at: "2027-01-01T00:17:54.413059+00:00"
---

# muse-feishu-bridge

## 出来ること

- READMEによると、FeishuのメッセージをMuseへ渡し、Museの応答をFeishuへ返すブリッジです。受信メッセージの重複排除、許可ユーザーの制限、添付ファイル処理、返信の分割・再試行、ストリーミング表示、複数ボット間のメッセージ連携などを説明しています。これらはREADMEに記載された機能で、独立した動作確認は提供資料から確認できません。

## 目的・背景

- Feishu上でMuseとチャットできるようにするための橋渡しツールです。READMEでは、Feishu企業自建アプリとWebSocket長接続を使い、「不需要公网回调地址」と説明しています。

## 依存関係

- READMEの手順ではnpmで依存関係を導入し、TypeScriptプロジェクトをビルドします。FeishuアプリのApp ID・App Secret、Muse側のhook設定も必要とされています。

## 実行条件

- READMEには`npm install`、`npm run build`、`npm run check-config`、`node dist/daemon.js`の手順があります。Feishuアプリの作成・権限設定・イベント購読と、設定ファイルの準備が必要です。対応OSや必要なNode.jsのバージョンは、提供されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨手順は、`npm install && npm run build`の後に`npm run onboard -- --name "我的 Muse"`を実行し、表示されたQRコードをFeishuで確認する方法です。手動設定では、Feishu企業自建アプリ、長接続イベント購読、権限、App ID・App Secret、許可ユーザーを設定してからビルド・設定確認・daemon起動を行います。

## 変更履歴

- 2027-01-01: 初回登録
