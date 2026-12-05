---
name: "ccusage"
genre: "coding-agent"
url: "https://github.com/ccusage/ccusage"
repo: "ccusage/ccusage"
license: "MIT"
stars: 19541
language: "Rust"
created: "2025-05-29"
updated: "2026-11-22"
forks: 935
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25238
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:39:15.353979+00:00"
---

# ccusage

> 出典の確認日時: 2026-11-22 13:38 UTC ～ 2026-11-22 13:39 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code、Codex、OpenCodeなど対応するコーディングエージェントCLIのローカル利用データを読み取り、トークン使用量とコストを日・週・月・セッション単位で表示する。エージェント別レポート、期間指定、JSON出力、モデル別内訳などもREADMEに記載されている。

## 目的・背景

- 複数のコーディングエージェントCLIに分散した利用データをまとめ、使用量やコストを確認するためのCLI。READMEはローカルデータの分析を用途として説明している。

## 依存関係

- READMEのQuick Startは `npx ccusage@latest`。npm、Nix、Bun、pnpm等からの起動例も記載されている。

## 実行条件

- 対応するエージェントCLIの利用データがローカルに存在すること。pi-agentについてはセッションのパスや `~/.pi/agent` を指定する例が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx ccusage@latest` で起動。全検出元の日別レポートは `ccusage daily`、Codexに絞る場合は `ccusage codex daily`。

## 変更履歴

- 2026-12-05: 初回登録
