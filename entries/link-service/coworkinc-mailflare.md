---
name: "Mailflare"
genre: "link-service"
url: "https://github.com/coworkinc/mailflare"
repo: "coworkinc/mailflare"
license: "AGPL-3.0"
stars: 9359
language: "TypeScript"
created: "2026-05-26"
updated: "2026-12-21"
forks: 1761
open_issues: 76
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 88341
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるEmail Routing、DNS、MX、SPF、DKIM設定の自動処理は、READMEで確認できない。メールの送受信や添付保存などの実用・再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122512295406293189"]
fetched_at: "2026-12-22T11:37:00.126146+00:00"
---

# Mailflare

## 出来ること

- READMEでは、独自ドメインのメールを含むアプリ群をCloudflare、Vercel、Dockerにデプロイできるセルフホスト型サービスと説明している。メールの送受信にはCloudflare Email、Resend、Amazon SES、SMTP、IMAPのプラグインが案内されている。Cloudflare R2はファイル保存の既定プラグインとして記載されている。

## 目的・背景

- READMEはMailflareをGoogle Workspaceのセルフホスト代替として紹介している。

## 依存関係

- CloudflareデプロイではCloudflareアカウント、対象ドメイン、Cloudflare APIトークン（CF_TOKEN）が必要。Docker構成はSQLiteとローカルファイルを使うとREADMEに記載されている。

## 実行条件

- READMEにCloudflare、Vercel、Dockerへのデプロイ方法が記載されている。Cloudflare手順では指定された権限を持つAPIトークンを設定し、アプリ名をmailflareのままにして、/setupで管理者アカウントを作成する。

対応言語: READMEはMailflareが34言語をサポートすると記載し、日本語を含む。これはREADMEに記載されたサービスの言語サポートであり、個別のメール機能の入出力言語を示すものではない。（出典: https://github.com/coworkinc/mailflare）
日本語対応: README記載のサービス対応言語に日本語を含む。メール本文の処理言語など、機能別の対応範囲はREADMEの記載からは確認できない。（出典: https://github.com/coworkinc/mailflare）

## 最短手順

- Cloudflareの場合、READMEのDeployボタンからデプロイし、CF_TOKENを設定する。アプリの/setupで管理者アカウントを作成し、同じCloudflareアカウントのドメインを追加して、メールボックスを作成する。READMEはテストメッセージの送信も案内している。

## 変更履歴

- 2026-12-22: 初回登録
