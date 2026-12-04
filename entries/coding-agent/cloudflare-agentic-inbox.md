---
name: "Agentic Inbox"
genre: "coding-agent"
url: "https://github.com/cloudflare/agentic-inbox"
flags: ["unverified"]
risk_notes: "共有Cloudflare Accessポリシーを通過した利用者は全メールボックスにアクセスでき、メールボックス単位の認可はないとREADMEに記載されています。デプロイ先ではAccess設定と利用者の範囲を確認してください。"
repo: "cloudflare/agentic-inbox"
stars: 8848
forks: 1166
open_issues: 65
size_kb: 3486
language: "TypeScript"
created: "2026-04-10"
updated: "2026-04-23"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120040004907102557"]
fetched_at: "2026-11-27T09:19:57.929841+00:00"
---

# Agentic Inbox

## 出来ること

- Cloudflare Email Routingを使ったメールの送受信、フォルダ整理、検索、添付ファイル管理に対応するセルフホスト型メールクライアントです。内蔵AIエージェントは受信メールの閲覧・検索や返信案の作成を行い、新着メールへの返信案も自動生成します。送信には明示的な確認が必要とREADMEに記載されています。

## 目的・背景

- Cloudflareアカウント上でメールを管理し、メール用のAIエージェントやMCP接続を利用するためのアプリケーションです。

## 依存関係

- Cloudflare Workers、Durable Objects（SQLite）、R2、Email Routing、Email Service、Workers AI、Cloudflare Accessを利用します。フロントエンドはReact 19、バックエンドはHonoです。

## 実行条件

- Cloudflareアカウントとドメインが必要です。受信にはEmail Routing、送信にはEmail Service、エージェントにはWorkers AIを有効にします。本番・共有環境ではCloudflare Accessの設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、Cloudflareへのデプロイ後にAccessを有効化し、表示されたPOLICY_AUDとTEAM_DOMAINをWorker secretsに設定、Email Routingのcatch-allルールをWorkerへ転送し、Email Serviceを有効化してからメールボックスを作成する手順を案内しています。ローカル開発はnpm install、npm run devです。

## 変更履歴

- 2026-12-04: 初回登録
