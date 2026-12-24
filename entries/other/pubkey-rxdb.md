---
name: "RxDB"
genre: "other"
url: "https://github.com/pubkey/rxdb"
repo: "pubkey/rxdb"
license: "Apache-2.0"
stars: 23469
language: "TypeScript"
created: "2016-12-02"
updated: "2026-12-24"
forks: 1191
open_issues: 45
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 768100
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135775188335599953"]
fetched_at: "2026-12-24T05:11:04.825660+00:00"
---

# RxDB

## 出来ること

- READMEによると、RxDBはJavaScriptアプリ向けのlocal-first NoSQLデータベースです。端末上のデータベースに対する読み書きとリアクティブなクエリを提供し、Sync Engineで既存バックエンドとデータを複製できます。複製先としてGraphQL、CouchDB、WebSocket、WebRTC、Supabase、Firestoreなどのプラグインが列挙されています。

## 目的・背景

- アプリがローカルデータを使って動作し、サーバーへの問い合わせを待たずにクエリできる構成をREADMEは説明しています。READMEでは、複製に特定のクラウドやバックエンドデータベースを要求しないとしています。これらはREADME上の説明であり、独立した性能検証ではありません。

## 依存関係

- READMEの例はTypeScriptで、`rxdb/plugins/core`と`rxdb/plugins/storage-localstorage`からインポートし、`getRxStorageLocalstorage()`をストレージとして指定しています。ストレージ実装は環境に応じて選択する構成です。

## 実行条件

- READMEは対応ランタイムとしてブラウザー、Node.js、Electron、React Native、Capacitor、Deno、Bunを挙げています。実際に利用できるストレージはランタイムや選択するストレージ実装によって異なり、一部はRxDB Premiumと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`createRxDatabase`でデータベースを作成し、`addCollections`でスキーマを登録します。その後、`find({ selector: { done: false } }).$.subscribe(...)`で条件に一致する文書の変更を購読し、`insert`で文書を追加しています。

## 変更履歴

- 2026-12-24: 初回登録
