---
name: "Jev Review"
genre: "eval"
url: "https://github.com/NiazMorshed2007/jev-review"
repo: "NiazMorshed2007/jev-review"
license: "MIT"
stars: 265
language: "TypeScript"
created: "2026-09-17"
updated: "2026-09-17"
forks: 27
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2867
archived: false
flags: ["unverified"]
risk_notes: "Jev APIのトークン上限はREADMEでも未公開情報に基づく概算とされ、変更される可能性があります。料金、無料枠、APIキー取得条件は添付READMEでは確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2131018797427417270"]
fetched_at: "2026-12-28T02:42:05.031673+00:00"
---

# Jev Review

## 出来ること

- Claude Code、Codex、Cursor、OpenCode向けのローカルMCPサーバー。Jev APIにタスクや差分などのコンテキストを送り、正確性、複雑さ、可読性、保守性、テスト品質、セキュリティなどの品質指標ごとにスコアと信頼度を受け取る。前回評価を渡すと指標ごとの差分も返す。原因の説明やコード変更は行わず、弱点の診断と修正はコーディングエージェントが担当する。

## 目的・背景

- 実装中の区切りごとに品質評価を繰り返し、改善前後の指標を比較するためのツール。全体を単一の総合点にまとめず、独立した指標を提示する。

## 依存関係

- Node.js 20以降、Jev APIキー、対応するコーディングクライアントが必要。外部へのリクエストは設定したJev APIへの直接通信とREADMEに記載されている。

## 実行条件

- ローカルNode.jsプロセスとしてMCP stdioで起動する。README記載の対応クライアントはClaude Code、Codex、Cursor、OpenCode。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `JEV_API_KEY`を設定する。2. `npx plugins add NiazMorshed2007/jev-review`を実行し、インストーラーでクライアントを選ぶ。3. クライアントを再起動し、実装中に`jev-review`の利用を依頼する。OpenCodeはREADMEに手動MCP設定手順が記載されている。

## 変更履歴

- 2026-12-28: 初回登録
