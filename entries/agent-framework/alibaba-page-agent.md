---
name: "Page Agent"
genre: "agent-framework"
url: "https://github.com/alibaba/page-agent"
repo: "alibaba/page-agent"
license: "MIT"
stars: 29810
language: "TypeScript"
created: "2025-09-23"
updated: "2026-12-14"
forks: 2638
open_issues: 112
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 3456
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証をしていない。対応する自然言語と日本語対応の範囲はREADMEから確認できない。デモ用テストLLM APIの利用条件はリンク先の規約に従うが、ここでは詳細を確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134976361249091873"]
fetched_at: "2026-12-21T16:38:37.371327+00:00"
---

# Page Agent

## 出来ること

- 公式READMEによると、Page AgentはWebページ内で動くJavaScriptのGUIエージェントで、DOMをテキストとして操作する。READMEは、スクリーンショットやマルチモーダルLLMを必要としないこと、主要なモデルやローカルに配置したモデルを利用できることを説明している。Chrome拡張による複数ページ操作とMCPサーバーも案内されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、SaaS製品へのAIコパイロット追加、フォーム入力、アクセシビリティ支援、複数ページ操作、MCP経由のブラウザー制御を用途として挙げている。用途や効果はプロジェクト作者の説明。

## 依存関係

- NPM導入手順では `page-agent` をインストールする。READMEは別途Zodをpeer dependencyとして言及している。実際の依存関係の詳細はREADME中の記載だけでは確認できない。

## 実行条件

- READMEの例はJavaScriptを実行できるWebページでの利用を示す。デモ用スクリプトはjsDelivrから読み込み、技術評価用の無料テストLLM APIを使うと説明されている。NPM例では `PageAgent` にモデル名、base URL、APIキー、言語設定を渡す。対応する自然言語、日本語対応、各APIの料金や利用条件の詳細はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのNPM例に従い、`npm install page-agent` を実行する。JavaScriptから `PageAgent` を読み込み、`model`、`baseURL`、`apiKey`、`language` を指定してインスタンスを作成し、`agent.execute('Click the login button')` のように操作指示を渡す。これはREADME掲載の手順で、実用性・再現性は未確認。READMEには、試用用としてデモスクリプトをHTMLに読み込む一行の方法もあるが、技術評価専用の無料テストLLM APIを利用する旨が記載されている。

## 変更履歴

- 2026-12-22: 初回登録
