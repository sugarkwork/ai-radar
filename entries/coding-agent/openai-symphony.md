---
name: "Symphony"
genre: "coding-agent"
url: "https://github.com/openai/symphony"
flags: ["unverified"]
risk_notes: "信頼できる環境でのテストを想定した技術プレビュー。投稿の隔離実行について、具体的な隔離方式やセキュリティ保証は添付READMEでは確認できない。"
repo: "openai/symphony"
stars: 28567
forks: 2930
open_issues: 0
size_kb: 30620
language: "Elixir"
created: "2026-02-26"
updated: "2026-09-15"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AIExplorerTim/status/2134499050837991830"]
fetched_at: "2026-12-21T10:22:41.878326+00:00"
---

# Symphony

## 出来ること

- 公式デモの説明では、Linearのボードを監視して実装エージェントを起動し、CI状態、PRレビュー、複雑度分析、動画などの作業証跡を提示する。承認後にPRを取り込む流れを示している。

## 目的・背景

- プロジェクトの作業を自律的な実装実行に変換し、チームが個々のエージェントの監督より作業管理に集中できるようにする。公式READMEではハーネスエンジニアリングを導入したコードベースに適すると説明している。

## 依存関係

- 実験的なElixir実装が提供されている。具体的な依存パッケージは添付READMEでは不明。

## 実行条件

- 信頼できるテスト環境を想定。Elixir実装の環境構築手順は elixir/README.md を参照。OSやバージョン要件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Elixir実装を使う場合は https://github.com/openai/symphony/blob/main/elixir/README.md を開き、環境構築と実行の手順に従う。独自実装の場合は https://github.com/openai/symphony/blob/main/SPEC.md をコーディングエージェントに提示する。

## 変更履歴

- 2026-12-22: 初回登録
