---
name: "Loutre"
genre: "mcp-server"
url: "https://github.com/come25136/loutrejs"
flags: ["unverified"]
risk_notes: "投稿のパッケージ名 @lourejs/mcp はREADMEのパッケージ一覧に記載がなく、名称と公開状況は未確認。v0.xでは公開APIに破壊的変更の可能性がある。"
repo: "come25136/loutrejs"
stars: 3
forks: 0
open_issues: 3
size_kb: 9853
language: "TypeScript"
created: "2026-08-24"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 33
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/come25136/status/2121969330841895028"]
fetched_at: "2026-12-21T11:44:16.681226+00:00"
---

# Loutre

## 出来ること

- READMEによると、HTTP・Tasks・Triggers・QueuesをApplication GraphにまとめるTypeScriptフレームワーク。hello-mcpはStreamable HTTPで挨拶Toolを呼び出す例、mcp-counterはOAuthスコープを使う例。実用・再現性は未確認。

## 目的・背景

- Application Definitionとランタイム固有の起動処理を分離し、CLIとランタイムでアプリケーションモデルを共有する設計。

## 依存関係

- READMEにはコアの @loutrejs/loutre、Node.js用の @loutrejs/node、キュー用の @loutrejs/bullmq、CLI用の @loutrejs/cli が掲載されている。MCP固有の依存関係はREADMEでは不明。

## 実行条件

- READMEはNode.js、Bun、Cloudflare Workers、AWS Lambda、Electronをランタイムとして挙げる。各環境で利用可能な機能の詳細は別ドキュメント参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm create loutre@latest my-app → cd my-app → npm run dev。READMEではスターターを選択できると説明している。MCP固有の例は examples/hello-mcp/ と examples/mcp-counter/ を参照。

## 変更履歴

- 2026-12-22: 初回登録
