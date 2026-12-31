---
name: "Lago"
genre: "other"
url: "https://github.com/getlago/lago"
repo: "getlago/lago"
stars: 11047
forks: 832
open_issues: 36
size_kb: 157085
language: "Go"
created: "2022-02-28"
updated: "2026-12-31"
archived: false
license: "AGPL-3.0"
commits_30d: 18
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138322724430778496"]
fetched_at: "2026-12-31T18:01:26.118320+00:00"
---

# Lago

## 出来ること

- READMEによると、製品から送られる利用イベントをメータリングし、料金設定・クレジット・利用権限・請求書・決済へつなげる。トークン、計算資源、API呼び出しなどの利用量を扱う。

## 目的・背景

- 利用量から収益までを扱うプログラム可能な課金基盤。READMEは、REST API、SDK、Webhook、MCP server、UIを通じて、アプリケーションや社内ツール、エージェントが同じ課金機能を利用できると説明している。

## 依存関係

- READMEのローカルAI課金デモではDocker、curl、jqが必要。リポジトリ全体の必須依存関係は、提示されたREADME範囲からは確認できない。

## 実行条件

- README記載のデモは `./examples/agentic-ai-demo/run.sh` で起動する。ポート8080または3001が使用中の場合は `LAGO_DEMO_UI_PORT` と `LAGO_DEMO_API_PORT` を設定する。READMEはデモがローカルで動作し、Lago Cloudへアクセスしないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカルデモ手順は、Docker、curl、jqを用意し、リポジトリで `./examples/agentic-ai-demo/run.sh` を実行する。終了後のデータ削除には `./examples/agentic-ai-demo/run.sh --cleanup` を使う。

## 変更履歴

- 2026-12-31: 初回登録
