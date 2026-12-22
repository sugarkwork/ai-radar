---
name: "Pi Agent 原理与实现：从零到一实现一个 AI Agent"
genre: "agent-framework"
url: "https://github.com/cellinlab/how-pi-agent-works"
repo: "cellinlab/how-pi-agent-works"
license: "MIT"
stars: 1013
language: "unknown"
created: "2026-05-26"
updated: "2026-05-26"
forks: 91
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 544
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/JamesX_ai/status/2122626563292160335"]
fetched_at: "2026-12-22T20:54:47.697366+00:00"
---

# Pi Agent 原理与实现：从零到一实现一个 AI Agent

## 出来ること

- READMEによると、Pi AgentのAgent Loop、メッセージ、ストリーミングイベント、ツール呼び出し、セッションツリー、コンテキスト圧縮を解説します。4つのTypeScriptデモで最小ループからツール、セッション、圧縮へ段階的に進み、React + Node.js + TypeScriptによる教学版Agentも扱います。

## 目的・背景

- Pi Agentの核心的な仕組みをエンジニアリングの観点から解説し、教学用Agentの実装を通じて学ぶことを目的とするチュートリアルプロジェクトです。READMEはearendil-works/piとpi.dev公式ドキュメントを参考資料として挙げています。

## 依存関係

- READMEに記載された構成要素はVitePress、TypeScript、React、Node.jsです。個別のバージョンやその他の依存パッケージはREADMEに記載されていません。

## 実行条件

- チュートリアルサイトは `npm install` の後に `npm run docs:dev` で起動します。デモは `npm run demo:01` から `npm run demo:04` で実行できます。任意の実モデル疎通デモには `OPENAI_COMPATIBLE_BASE_URL`、`OPENAI_COMPATIBLE_API_KEY`、`OPENAI_COMPATIBLE_MODEL` の環境変数を設定します。教学版Agentは `npm run teaching-agent:dev` で起動します。README記載の手順に基づく登録であり、実行・再現性は独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `npm install` を実行し、チュートリアルサイトは `npm run docs:dev`、段階的デモは `npm run demo:01` から `npm run demo:04`、教学版Agentは `npm run teaching-agent:dev` で起動します。

## 変更履歴

- 2026-12-22: 初回登録
