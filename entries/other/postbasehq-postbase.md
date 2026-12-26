---
name: "Postbase"
genre: "other"
url: "https://github.com/postbasehq/postbase"
repo: "postbasehq/postbase"
license: "AGPL-3.0"
stars: 35
language: "TypeScript"
created: "2026-09-10"
updated: "2026-12-01"
forks: 6
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 3255
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:06.849913+00:00"
---

# Postbase

## 出来ること

- SNS投稿を作成・予約し、接続したチャネルへ公開するスケジューラー。READMEによると、ダッシュボードまたはMCPクライアントから操作でき、アプリ内AIエージェントは投稿案を作成し、利用者の確認後に予約する。対応チャネルとしてX、LinkedIn、Bluesky、Mastodon、TikTok、YouTubeを記載。

## 目的・背景

- AIクライアントからSNS投稿の下書きや予約を扱える、MCP対応のソーシャルメディアスケジューラーとして説明されている。

## 依存関係

- README記載の技術構成はNext.js App Router、TypeScript、Tailwind、Supabase（Postgres、Auth、Storage）、Vercel Cron。MCPサーバーは別リポジトリの`@postbasehq/mcp`として案内されている。

## 実行条件

- READMEのセルフホスト手順では、Node.js/npm環境で依存関係をインストールし、`.env.local`にSupabaseキー等を設定してデータベーススキーマを適用する。ローカルで予約公開処理を動かす場合は`npm run poll`を別ターミナルで実行。READMEは本番環境ではVercel Cronが毎分公開エンドポイントを呼び出す構成と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install`を実行し、`.env.example`を`.env.local`へコピーしてSupabaseキー等を設定。`supabase/migrations/`のスキーマをSupabase SQL EditorまたはCLIで適用し、`npm run dev`で起動する。ローカル予約公開処理を使う場合は別ターミナルで`npm run poll`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
