---
name: "Next.js SaaS Starter"
genre: "other"
url: "https://github.com/nextjs/saas-starter"
repo: "nextjs/saas-starter"
license: "MIT"
stars: 16302
language: "TypeScript"
created: "2024-09-10"
updated: "2025-12-11"
forks: 2763
open_issues: 58
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 403
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:16:34.060379+00:00"
---

# Next.js SaaS Starter

## 出来ること

- Next.jsを使ったSaaSアプリのスターターテンプレート。READMEには、Stripe Checkoutにつながる料金ページ、ユーザーとチームのCRUDを備えたダッシュボード、Owner/Memberの基本的なRBAC、Stripe Customer Portalによるサブスクリプション管理、メールアドレスとパスワードによる認証、ルート保護、アクティビティログが記載されています。

## 目的・背景

- READMEでは、学習用としても使える意図的に最小限のテンプレートと説明されています。

## 依存関係

- README記載の構成はNext.js、Postgres、Drizzle、Stripe、shadcn/uiです。導入手順ではpnpmを使用し、ローカルでStripe CLIにログインします。

## 実行条件

- READMEの手順は、Stripe CLIのインストールとStripeアカウントへのログイン、環境変数の設定、Postgres接続情報を前提としています。本番運用ではStripeのWebhook設定と、BASE_URL、STRIPE_SECRET_KEY、STRIPE_WEBHOOK_SECRET、POSTGRES_URL、AUTH_SECRETの設定が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/nextjs/saas-starter`、`cd saas-starter`、`pnpm install`。Stripe CLIで`stripe login`した後、`pnpm db:setup`、`pnpm db:migrate`、`pnpm db:seed`を実行し、`pnpm dev`で開発サーバーを起動します。StripeのWebhookをローカルで受ける場合は`stripe listen --forward-to localhost:3000/api/stripe/webhook`を実行します。

## 変更履歴

- 2026-12-26: 初回登録
