---
name: "Mailflare"
genre: "other"
url: "https://github.com/hieunc229/mailflare"
repo: "hieunc229/mailflare"
license: "AGPL-3.0"
stars: 7444
language: "TypeScript"
created: "2026-05-26"
updated: "2026-11-21"
forks: 1313
open_issues: 50
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 74092
archived: false
flags: ["unverified"]
risk_notes: "メール送信の到達性に関するREADMEの主張は独立に確認していません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119620743126224989"]
fetched_at: "2026-11-22T16:37:09.669620+00:00"
---

# Mailflare

> 出典の確認日時: 2026-11-22 16:36 UTC ～ 2026-11-22 16:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- カスタムドメインのメールボックス、受信メールのルーティング、カレンダー、予約リンク、ファイル共有を提供します。AIエージェントからメール検索、返信の下書き、イベント管理ができ、MCP経由で他のAIツールと接続できます。

## 目的・背景

- Google Workspaceのセルフホスト可能な代替として、メール、カレンダー、ドライブ、予約、組み込みAIエージェントをまとめて提供します。

## 依存関係

- データベースはCloudflare D1が既定で、PostgreSQL、MySQL、Turso/libSQL、ローカルSQLiteにも切り替え可能です。ファイル保存先はCloudflare R2、Backblaze B2、AWS S3に対応。ホスティングはCloudflare WorkersまたはDockerコンテナです。メール送受信にはCloudflare Email、Resend、Amazon SESを利用できます。

## 実行条件

- CloudflareへのデプロイではCloudflare APIトークンCF_TOKENが必要です。DockerではSQLiteとローカルファイルを使う構成が案内されています。

対応言語: READMEによればUIは34言語に対応し、日本語を含む。（出典: https://github.com/hieunc229/mailflare）
日本語対応: README記載のUI対応言語に日本語を含む。（出典: https://github.com/hieunc229/mailflare）

## 最短手順

- Cloudflareの場合はREADMEのDeploy to Cloudflareからデプロイし、アプリの/setupを開いて管理者アカウントを作成します。その後、同じCloudflareアカウントのドメインを追加して最初のメールボックスを作成します。Dockerの場合は.env.docker.exampleを.env.dockerにコピーし、docker compose up -d --buildを実行します。

## 変更履歴

- 2026-12-05: 初回登録
