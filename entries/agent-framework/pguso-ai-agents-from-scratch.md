---
name: "AI Agents From Scratch"
genre: "agent-framework"
url: "https://github.com/pguso/ai-agents-from-scratch"
repo: "pguso/ai-agents-from-scratch"
license: "MIT"
stars: 4943
language: "TypeScript"
created: "2025-10-23"
updated: "2026-12-14"
forks: 714
open_issues: 11
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1844
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2132873465619456075"]
fetched_at: "2026-12-26T08:18:26.033618+00:00"
---

# AI Agents From Scratch

## 出来ること

- READMEでは、ローカルLLMの読み込みと実行、プロンプトと応答、ストリーミング、ツール定義とFunction Calling、セッションをまたぐメモリ、ReAct、AoT、エラー処理、Tree of Thought、Graph of Thoughtなどを順に扱うと説明されています。例のコードを実行・変更して学ぶ構成です。

## 目的・背景

- フレームワークを使う前に、LLM・ツール・エージェント構成の基本や、エージェントフレームワークの設計判断を例を通じて理解することを目的としています。READMEは、コード学習にGitHubリポジトリ、概念説明にコンパニオンサイトを使う流れを案内しています。

## 依存関係

- READMEに記載された導入手順は `npm install` です。ローカルLLMとnode-llama-cppを使用すると説明されています。個別の依存パッケージ一覧やバージョン条件は、ここで確認できたREADME本文には記載されていません。

## 実行条件

- README記載の前提はNode.js 18以上、RAM 8GB以上（16GB推奨）です。モデルをダウンロードして `./models/` に置く必要があると案内されています。TypeScriptの例は `tsx` で直接実行し、ビルド工程は不要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`npm install` を実行してから、たとえば `npx tsx examples/01_intro/intro.ts` または `npx tsx examples/09_react-agent/react-agent.ts` を実行します。事前にモデルを取得して `./models/` に配置してください。READMEには詳細を `DOWNLOAD.md` で確認するよう記載されています。

## 変更履歴

- 2026-12-26: 初回登録
