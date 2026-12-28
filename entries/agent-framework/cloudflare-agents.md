---
name: "Cloudflare Agents"
genre: "agent-framework"
url: "https://github.com/cloudflare/agents"
repo: "cloudflare/agents"
license: "MIT"
stars: 6340
language: "TypeScript"
created: "2025-01-29"
updated: "2026-12-25"
forks: 926
open_issues: 203
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 70594
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/mingzi206/status/2125162021742374930"]
fetched_at: "2026-12-28T01:21:33.206350+00:00"
---

# Cloudflare Agents

## 出来ること

- READMEでは、永続状態、型付きRPC、スケジュール実行、WebSocket、AIチャット、MCPのサーバー・クライアント、ワークフロー、音声、ブラウザーエージェント、Code Mode、隔離Worker内での生成コード実行などを挙げている。これらはREADMEに記載された機能説明で、個別の実機検証結果ではない。

## 目的・背景

- Cloudflare Durable Objectsを基盤に、状態・ストレージ・ライフサイクルを持つエージェント実行環境を構築するTypeScript SDK。READMEは、アイドル時に休止して要求時に起動する設計も説明している。

## 依存関係

- READMEの設定例ではCloudflare Durable Objects、SQLite-backed export、`cloudflare.config.ts` のDurable Object binding、`nodejs_compat` compatibility flagを使用する。既存プロジェクトへの導入例は `npm install agents`。

## 実行条件

- READMEにはCloudflare Workers向けの設定例があり、互換性日付 `2026-06-11`、`nodejs_compat`、SQLiteストレージのDurable Object exportが示されている。利用環境の詳細な要件やローカル実行条件は、このREADMEの記載範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新規作成は `npm create cloudflare@latest -- --template cloudflare/agents-starter`。既存プロジェクトには `npm install agents`。READMEの例では `Agent` を継承したクラスに初期状態と `@callable()` メソッドを定義し、`routeAgentRequest` で要求をルーティングする。

## 変更履歴

- 2026-12-28: 初回登録
