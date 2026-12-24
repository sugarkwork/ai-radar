---
name: "PGlite"
genre: "other"
url: "https://github.com/electric-sql/pglite"
repo: "electric-sql/pglite"
license: "Apache-2.0"
stars: 16478
language: "TypeScript"
created: "2024-02-19"
updated: "2026-12-23"
forks: 507
open_issues: 212
commits_30d: 35
commit_cadence: "daily"
commits_90d: 100
size_kb: 35714
archived: false
flags: ["unverified"]
risk_notes: "単一ユーザー・単一接続の制限があります。複数の同時接続、サーバー側運用、共有永続ストレージ、スケーリングが必要な用途にはREADMEがクラウドまたはマネージドPostgresへの移行を案内しています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135786009514107284"]
fetched_at: "2026-12-24T05:16:14.636962+00:00"
---

# PGlite

## 出来ること

- PostgresをWASMにコンパイルし、TypeScriptクライアントライブラリとしてブラウザー、Node.js、Bun、Denoで利用できます。インメモリ利用に加え、ブラウザーではIndexedDB、Node.js・Bun・Denoではファイルシステムへの永続化方法がREADMEに記載されています。pgvectorやPostGISを含むPostgres拡張にも対応するとREADMEは説明しています。

## 目的・背景

- Postgresをローカル開発、ブラウザー内アプリ、テスト、サンドボックスで使うためのプロジェクトです。READMEによると、Postgresの通常のプロセスフォーク方式はWASM環境で使えないため、Postgresのsingle user modeを基礎にJavaScript環境から操作する入出力経路を用意しています。

## 依存関係

- READMEの利用例では、パッケージマネージャー経由で@electric-sql/pgliteを導入します。READMEは利用時にほかの依存関係のインストールは不要と説明しています。ビルドにはDocker、Node.js v20以上、pnpmが必要と記載されています。

## 実行条件

- README記載の実行環境はブラウザー、Node.js、Bun、Denoです。ブラウザーではIndexedDB、Node.js・Bun・Denoではファイルシステムへの永続化例があります。制限として単一ユーザー・単一接続と明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは `npm install @electric-sql/pglite` を実行し、`import { PGlite } from "@electric-sql/pglite"` として読み込みます。`const db = new PGlite()` でインメモリDBを作成し、`await db.query("select 'Hello world' as message;")` のようにクエリを実行する手順がREADMEにあります。ブラウザー向けの導入例とIndexedDBへの保存例もREADMEに掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
