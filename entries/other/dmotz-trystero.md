---
name: "Trystero"
genre: "other"
url: "https://github.com/dmotz/trystero"
repo: "dmotz/trystero"
stars: 2929
forks: 175
open_issues: 9
size_kb: 3867
language: "TypeScript"
created: "2020-10-26"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AKhomssi/status/2138139014435922284"]
fetched_at: "2026-12-30T16:42:58.641642+00:00"
---

# Trystero

## 出来ること

- ブラウザー間のWebRTC接続を使い、ユーザー単位・ルーム共有の状態同期、ユーザー識別、ルームのパスワードと人数制限、ロール管理、イベント/RPC、ファイル転送、音声・動画・画面共有を実装できるとREADMEに記載されています。これらの機能説明はREADMEに基づくもので、独立した実機検証はしていません。

## 目的・背景

- READMEは、マルチプレイヤー機能のためにサーバー、認証、課金、データベースなどを用意する負担を避け、ブラウザー同士でデータをやり取りするアプリを作る目的を説明しています。

## 依存関係

- READMEのQuickstartではnpmから `trystero` をインストールする手順が示されています。ビルド工程を省く方法として、scriptタグから `https://esm.run/trystero` をimportする例もあります。

## 実行条件

- READMEの例はブラウザー上で動くJavaScriptを対象にし、WebRTCによるブラウザー間接続を説明しています。同一ブラウザープロファイルのタブは同じuserIdを共有するため、同じ端末で別ユーザーとして試す場合はPrivate/Incognitoウィンドウを使うか、ルーム設定で `identity: 'none'` を指定するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i trystero` でインストールします。2. `joinRoom` をimportし、グローバルに一意な `appId` とルーム名を指定して `joinRoom({appId: 'your-app.example.com'}, 'room-name')` を呼びます。3. `room.makeUserState(...)` などで状態を作り、`set` と `onChange` で更新・同期します。READMEには、同じページを2つのブラウザーで開いてカーソル同期を試す例があります。

## 変更履歴

- 2026-12-30: 初回登録
