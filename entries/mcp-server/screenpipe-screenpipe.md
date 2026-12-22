---
name: "screenpipe"
genre: "mcp-server"
url: "https://github.com/screenpipe/screenpipe"
repo: "screenpipe/screenpipe"
license: "unknown"
stars: 22829
language: "Rust"
created: "2024-06-19"
updated: "2026-12-21"
forks: 2351
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 764690
archived: false
flags: ["unverified"]
risk_notes: "READMEはLICENSE.mdを案内していますが、ライセンス本文は今回の確認資料に含まれていません。利用条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134416241117085785"]
fetched_at: "2026-12-21T16:50:08.795443+00:00"
---

# screenpipe

## 出来ること

- 公式READMEでは、PC上の作業をローカルに記録し、繰り返し行うワークフローとその手順・判断・例外を発見してレビューし、MCPサーバー、localhost:3030のREST API、JavaScript SDK、pipesを通じて既存のエージェントや自動化ツールへ渡せると説明されています。記録履歴は既定で端末に保存されるとの説明があります。クラウドAI、同期、連携サービス、チーム管理ストレージには別のデータ経路があるとREADMEに記載されています。

## 目的・背景

- READMEは、実際の作業を観察して自動化に向く反復ワークフローを見つけ、手順や例外を人が確認したうえで、実行先を選べるツールとして説明しています。

## 依存関係

- CLIの例は `npx screenpipe` を使用し、ClaudeとのMCP設定例は `claude mcp add screenpipe -- npx -y screenpipe-mcp@latest` です。READMEはCLI以外にmacOS・Windows・Linux向けデスクトップアプリも案内しています。

## 実行条件

- README記載のCLI手順は `npx screenpipe record`、続いて `npx screenpipe setup` です。READMEによると、ローカル記録と検索はセットアップ後オフラインで動作し、クラウドAI・同期・接続サービスにはネットワークが必要です。デスクトップアプリはmacOS、Windows、Linux向けとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例: `npx screenpipe record` を実行し、続けて `npx screenpipe setup` を実行します。Claude向けMCP設定例として `claude mcp add screenpipe -- npx -y screenpipe-mcp@latest` も掲載されています。これらはREADMEに記載された手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
