---
name: "Easy SaaS"
genre: "coding-agent"
url: "https://github.com/SCGamer30/easy-saas"
flags: ["unverified"]
risk_notes: "READMEの「月額$0」「約3分」は作者の説明。各外部サービスの現行料金・無料枠、所要時間は未確認。外部サービスの設定や認証が必要。"
repo: "SCGamer30/easy-saas"
stars: 2
forks: 0
open_issues: 0
size_kb: 264
language: "TypeScript"
created: "2026-03-19"
updated: "2026-05-07"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:47:58.070606+00:00"
---

# Easy SaaS

## 出来ること

- Next.js 16のSaaSスターター。READMEではClerkとConvexによる認証・データ同期、Resendによるメール、PostHog、Sentry、Upstash、Trigger.devとの連携を説明。Stripe決済とVercel AI SDK＋OpenRouterは任意で有効化する。

## 目的・背景

- SaaSの初期構築で繰り返すサービス連携をClaude Codeのセットアップ手順にまとめたスターター。

## 依存関係

- Node.js 20以上、Claude Code、GitHub CLI（gh）が前提。サービス連携には各種CLIやMCPを使用。決済を有効化する場合、StripeのAPIキーを手動で取得する必要がある。

## 実行条件

- READMEはGitHubリポジトリを用意してローカルにクローンする手順を推奨。MCPは必要なものを選択でき、未導入のものは手動手順にフォールバックすると説明。OSの正式な対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新規GitHubリポジトリをクローンし、そのディレクトリで `npx easy-saas init` を実行。Claude Codeで `/setup` を起動し、4つの質問に回答する。開発時は `npm run dev` と別ターミナルの `npm run convex:dev` を使用。決済は `/add-stripe`、AI機能は `/add-ai` で追加する。

## 変更履歴

- 2026-12-22: 初回登録
