---
name: "AI News Intelligence Digest for n8n"
genre: "agent-framework"
url: "https://github.com/alvintnw/news-intelligence-digest"
repo: "alvintnw/news-intelligence-digest"
stars: 13
forks: 1
open_issues: 0
size_kb: 24
language: "unknown"
created: "2026-10-15"
updated: "2026-10-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:18.036760+00:00"
---

# AI News Intelligence Digest for n8n

## 出来ること

- READMEによると、RSS/Atomフィードを2時間ごとに取得し、URL正規化で重複を避け、タイトルの語句類似度で同じ話題をまとめ、設定したトピックに基づいてスコアリングする。関連度の高い話題はClaudeで要約し、毎日07:30にTelegramへダイジェストを送る。Telegramコマンドでフィードやトピックを管理できる。

## 目的・背景

- 複数のニュースフィードから話題を集め、同一ニュースの重複をまとめて、指定トピックに沿った日次ダイジェストを作るn8nワークフローとしてREADMEで説明されている。効果の記述は作者による説明で、独立した実測結果ではない。

## 依存関係

- README記載の要件はn8n 1.x、PostgreSQL 13+、Telegram botとchat ID。Claude要約にはAnthropic APIキーが必要だが、キーなしでも要約分岐を外せばタイトルを使ったダイジェストは動作すると説明されている。

## 実行条件

- READMEのセットアップ手順では、SQLスキーマを実行し、ワークフローJSONをインポート、Postgres・Telegram・Anthropicの認証情報を設定し、プレースホルダーを置換する。Error Workflowを設定後、Manual Fetch、Manual Digestの順に実行してからワークフローを有効化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、1) `sql/schema.sql`を実行、2) `workflows/news_intelligence_digest.json`をn8nへインポート、3) Postgres・Telegram・Anthropicの認証情報とchat ID等のプレースホルダーを設定、4) Error Workflowを指定、5) Manual Fetch、続けてManual Digestを実行する。Anthropic要約を使わない場合は要約分岐を外す。

## 変更履歴

- 2026-12-27: 初回登録
