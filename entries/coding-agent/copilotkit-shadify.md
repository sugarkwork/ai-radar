---
name: "Shadify"
genre: "coding-agent"
url: "https://github.com/CopilotKit/shadify"
repo: "CopilotKit/shadify"
license: "MIT"
stars: 280
language: "TypeScript"
created: "2026-02-25"
updated: "2026-12-23"
forks: 20
open_issues: 6
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1331
archived: false
flags: ["unverified"]
risk_notes: "READMEは生成ページを「accessible, polished」と説明しているが、独立した品質評価や実利用での再現性は確認していない。投稿にあるSaaS分析画面の具体例も、READMEでは個別に確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2124809973888860251"]
fetched_at: "2026-12-27T10:47:09.451596+00:00"
---

# Shadify

## 出来ること

- READMEによると、自然言語でUIを説明すると、shadcn/uiコンポーネントを使ったライブで操作可能なページを生成し、Reactコードとしてエクスポートできる。構成はReact + ViteのUI、Hono + CopilotKitのruntime、FastAPI + LangGraphのagentからなる。

## 目的・背景

- READMEは、既存のshadcn/uiコンポーネントを組み合わせてUIを作り、生成結果をブラウザー上で確認しながらコードとして持ち出す用途を掲げている。

## 依存関係

- README記載の構成要素は、pnpm monorepo、React、Vite、Hono、CopilotKit、FastAPI、LangGraph、shadcn/ui。エージェントの検索ツールとしてTavilyも記載されている。

## 実行条件

- READMEのQuick Startは`pnpm install`後、`apps/runtime/.env`に`OPENAI_API_KEY`、`apps/agent/.env`に`OPENAI_API_KEY`と`TAVILY_API_KEY`を設定して`pnpm dev`を実行する手順。UIはlocalhost:5173、runtimeは4000、agentは8123で動作すると記載。各キーの取得条件や費用はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEに従って`pnpm install`を実行する。指定された環境変数を設定して`pnpm dev`を実行し、localhost:5173のUIを開く。

## 変更履歴

- 2026-12-27: 初回登録
