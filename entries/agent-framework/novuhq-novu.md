---
name: "Novu"
genre: "agent-framework"
url: "https://github.com/novuhq/novu"
repo: "novuhq/novu"
license: "unknown"
stars: 40549
language: "TypeScript"
created: "2021-08-26"
updated: "2026-12-27"
forks: 4607
open_issues: 97
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 554313
archived: false
flags: ["unverified"]
risk_notes: "リポジトリAPIでライセンスを確認できず、READMEにもライセンス条件の記載がありません。利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2125233088275820811"]
fetched_at: "2026-12-28T04:30:06.905556+00:00"
---

# Novu

## 出来ること

- 製品や既存のエージェントを、Inbox/In-App、Email、SMS、Push、Chat、Slack、Microsoft Teams、Telegram、WhatsAppなどの通信チャネルにつなぐAPIと会話モデルを提供するとREADMEで説明されています。製品向けには通知ワークフロー、条件分岐、ダイジェスト、埋め込みInboxや通知設定UIが挙げられています。

## 目的・背景

- READMEによると、Novuは複数チャネルの通知配信やプロバイダー連携、チャネルごとのWebhook処理を個別に構築・保守する負担をまとめる通信基盤です。Novu自体はエージェントではなく、利用者が構築したエージェントを通信チャネルにつなぐものと説明されています。

## 依存関係

- READMEには各機能を利用する際の依存パッケージや必要な外部サービスの網羅的な一覧はありません。

## 実行条件

- 利用開始手順として無料アカウントを作成し、ダッシュボードの案内に従う方法が記載されています。ACIのデモ用Novu Connectは `npx novu@latest connect` で起動する例があります。実行環境の詳細条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 製品向け利用では、README記載の手順に従い無料アカウントを作成してダッシュボードから開始します。ACIのデモを試す場合は `npx novu@latest connect` を実行します。READMEは、既存のClaude Managed AgentをSlack、Telegram、Emailに接続するデモとして紹介しています。

## 変更履歴

- 2026-12-28: 初回登録
