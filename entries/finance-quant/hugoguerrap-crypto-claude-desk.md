---
name: "Crypto Trading Desk"
genre: "finance-quant"
url: "https://github.com/hugoguerrap/crypto-claude-desk"
repo: "hugoguerrap/crypto-claude-desk"
license: "MIT"
stars: 123
language: "Python"
created: "2026-02-21"
updated: "2026-08-23"
forks: 32
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 783
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "README内でツール数の説明が83と95で一致せず、ソース導入手順のclone先も対象リポジトリURLと異なります。 README冒頭は「83 real-time tools」と記載する一方、機能一覧は9サーバー合計95 MCP toolsとしています。また、対象URLのリポジトリ名はcrypto-claude-deskですが、READMEのソース導入手順はcrypto-trading-deskをcloneするよう記載しています。どちらが正しいかはREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119524105766502884"]
fetched_at: "2026-11-22T14:24:53.018237+00:00"
---

# Crypto Trading Desk

> 出典の確認日時: 2026-11-22 14:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Claude Code上に7つの専門エージェントとMCPサーバー群を組み合わせ、暗号資産の市場データ確認、テクニカル指標計算、ニュース・センチメント調査、リスク分析、ポートフォリオ管理、予測の振り返りを行います。売買機能はローカルSQLiteを使うペーパートレードとして説明されています。README内のツール数は冒頭の83と一覧の合計95で食い違っています。

## 目的・背景

- 作者は、LangGraphやCrewAIなどを用いた複雑なオーケストレーションの代わりに、Claude Codeのエージェント、MCPサーバー、永続メモリ、モデルルーティングを活用する構成を説明しています。これはREADMEに記載された作者の説明です。

## 依存関係

- READMEは、Claude Code、uv、Python依存関係を挙げています。任意のダッシュボードにはNext.jsとnpmが必要とされています。各MCPサーバーは公開APIを利用し、APIキー不要とREADMEに記載されています。

## 実行条件

- READMEはmacOS、Linux、Windowsでのセットアップを説明しています。初回に`/crypto-trading-desk:setup`を実行し、利用例として`/crypto-trading-desk:quick BTC`を案内しています。ソース導入手順のclone先名は対象URLのリポジトリ名と異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のプラグイン導入手順は、`claude plugin marketplace add hugoguerrap/crypto-claude-desk`、`claude plugin install crypto-trading-desk@hugoguerrap`、Claude Code起動後に`/crypto-trading-desk:setup`を実行する流れです。続けて`/crypto-trading-desk:quick BTC`を試す例が示されています。

## 変更履歴

- 2026-12-05: 初回登録
