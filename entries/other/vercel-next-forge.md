---
name: "next-forge"
genre: "other"
url: "https://github.com/vercel/next-forge"
repo: "vercel/next-forge"
license: "MIT"
stars: 7825
language: "TypeScript"
created: "2023-01-02"
updated: "2026-12-08"
forks: 747
open_issues: 48
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20187
archived: false
flags: ["unverified"]
risk_notes: "Clerk、Stripe、Resendなどのサービスアカウント設定が必要とREADMEにあるが、各サービスの料金や無料利用条件はREADMEでは特定できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:15:21.216666+00:00"
---

# next-forge

## 出来ること

- Next.jsアプリ向けのTurborepoテンプレート。READMEには、マーケティングサイト、認証・DB連携付きアプリ、REST API、ドキュメント、メールテンプレート、Storybookを含む構成と、認証、決済、分析、監視、CMS、AI連携ユーティリティなどの機能が記載されている。

## 目的・背景

- SaaSアプリを作るための、統合されたツール群を備えた出発点として提供されている。READMEは「production-grade」と説明しているが、これはプロジェクト側の説明であり、独立した品質検証を示すものではない。

## 依存関係

- Node.js 20以上とBun（またはnpm、yarn、pnpm）が前提。ローカルでWebhookをテストする場合はStripe CLIも必要。READMEはClerk、Stripe、Resendなどのサービスアカウント設定を案内している。

## 実行条件

- 環境変数を設定し、必要なサービスアカウントを用意して開発サーバーを起動する。READMEはサービス別の料金や無料利用条件を明示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の作成コマンドは `npx next-forge@latest init`。その後、環境変数と必要なサービスアカウントを設定し、開発サーバーを起動する。

## 変更履歴

- 2026-12-26: 初回登録
