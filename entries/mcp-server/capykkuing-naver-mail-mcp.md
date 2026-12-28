---
name: "naver-mail-mcp"
genre: "mcp-server"
url: "https://github.com/CapyKkuing/naver-mail-mcp"
repo: "CapyKkuing/naver-mail-mcp"
license: "MIT"
language: "TypeScript"
created: "2026-10-25"
updated: "2026-12-11"
archived: false
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "公開サーバーの運用状況と、READMEに記載された実アカウントでの確認内容は独立確認していない。作者は一部操作を実アカウントで確認したと記載する一方、返信・転送・下書き・ラベル移動・ゴミ箱操作は実アカウント確認が進行中としている。"
stars: 8
forks: 3
open_issues: 0
size_kb: 450
commits_30d: 2
commits_90d: 27
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:45.297573+00:00"
---

# naver-mail-mcp

## 出来ること

- Naver MailをIMAP/SMTP経由でMCPクライアントに接続し、検索、閲覧、添付取得、返信・転送、下書き管理、ラベル操作などを行う。Gmail MCPと同名のツール群を掲げ、Gmail検索構文の一部にも対応するとREADMEに記載。IMAPの制約として、メールは一度に一つのメールボックスに属し、移動でIDが変わること、archive操作がないこと、スレッド検索で各メールボックスの最近1,000通のヘッダーを調べることなどを説明している。

## 目的・背景

- Naver MailをAIエージェントから扱うためのMCPサーバー。READMEでは、Naver公式サービスではなく、Naver Mailが提供するIMAP/SMTPを利用すると説明している。

## 依存関係

- ローカル実行にはNode.js 20以上が必要。READMEにはnpm、Cloudflare Workers/KVを使うデプロイ手順も記載されている。

## 実行条件

- 接続にはNaverの2段階認証を有効にしてアプリケーションパスワードを作成し、Naver Mail設定でIMAP/SMTPを有効にする必要があるとREADMEに記載。ローカル実行では環境変数NAVER_IDとNAVER_APP_PASSWORDを設定する。公開サーバーへの接続方法と、自分のPCまたはCloudflareアカウントへデプロイする方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Naver IDのセキュリティ設定で2段階認証を有効にし、アプリケーションパスワードを作成する。2. Naver MailのPOP3/IMAP設定でIMAP/SMTPを有効にする。3. README記載のMCPサーバーURLを対応クライアントのカスタムコネクター設定へ追加してログインする。ローカル実行ではNode.js 20以上を用意し、README記載のnpx設定と認証情報を設定する。

## 変更履歴

- 2026-12-28: 初回登録
