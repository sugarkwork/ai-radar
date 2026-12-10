---
name: "Supercov"
genre: "eval"
url: "https://github.com/supercorp-ai/supercov"
repo: "supercorp-ai/supercov"
license: "MIT"
stars: 182
language: "Rust"
created: "2026-08-23"
updated: "2026-12-10"
forks: 8
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 44188
archived: false
flags: ["unverified"]
risk_notes: "品質スコアとセキュリティ確認はTypeSafe AIのAPIキーを使う。README記載の料金目安はソース1MBあたり約1セントだが、実際の費用や結果は個別に確認されていない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/GitTrend0x/status/2130656319111671880"]
fetched_at: "2026-12-10T12:26:44.468476+00:00"
---

# Supercov

## 出来ること

- 既存のテストコマンドを実行し、行・分岐などのカバレッジと未解決のカバレッジ箇所を確認する。任意で、TypeSafe AIのJevを使ったコード品質スコア、セキュリティ確認、アサーションカバレッジ、ミューテーションテストも実行できる。READMEは、未カバー箇所を小さなテスト課題にし、変更前後の結果を比較するエージェント向けの使い方を説明している。

## 目的・背景

- READMEによると、コーディングエージェントが修正対象や追加すべきテストを判断できるよう、カバレッジや品質上の問題を提示する。カバレッジ測定はアカウントやAPIキーなしで利用でき、品質スコアなど一部機能はTypeSafe AIのキーを使う。これらはREADMEの説明であり、独立した実測結果ではない。

## 依存関係

- カバレッジ測定では利用者の既存テストコマンドを指定する。品質スコア、セキュリティ確認、アサーションカバレッジにはTypeSafe AIのAPIキーが必要。READMEはJavaScript、TypeScript、Rust、Python、Ruby、Go、Java、Kotlinを対応言語として掲載している。

## 実行条件

- Node.js経由なら `npx supercov -- npm test` のように `--` の後ろへ既存のテストコマンドを指定する。READMEにはCargo、uvx、RubyGems、Homebrewなどの導入方法も記載されている。品質スコアを実行する場合は `TYPESAFE_API_KEY` を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- カバレッジを測るには、プロジェクト内で `npx supercov -- npm test` を実行する。結果は `npx supercov runs latest` で確認でき、未カバー箇所は `npx supercov runs latest gaps --limit 10` で表示できる。品質スコアは `export TYPESAFE_API_KEY=...` の後に `npx supercov quality` を実行する。README記載のコマンドであり、ここでは実行・動作確認していない。

## 変更履歴

- 2026-12-10: 初回登録
