---
name: "WebLLM"
genre: "model-serving"
url: "https://github.com/mlc-ai/web-llm"
repo: "mlc-ai/web-llm"
stars: 19505
forks: 1440
open_issues: 181
size_kb: 69826
language: "TypeScript"
created: "2023-04-13"
updated: "2026-12-12"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 27
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2133915205113700853"]
fetched_at: "2026-12-23T11:08:51.785978+00:00"
---

# WebLLM

## 出来ること

- WebGPUを利用してブラウザー内でLLM推論を実行する。READMEはOpenAI API互換のチャット生成、ストリーミング、JSONモード、Web Worker・Service Worker対応を説明している。関数呼び出しは開発途上（WIP）。

## 目的・背景

- Webアプリにローカル推論を組み込み、推論時のサーバー処理を不要にする。NPC向け対話への応用は元投稿の構想であり、READMEはゲーム用の記憶・計画機構を提供すると述べていない。

## 依存関係

- npmパッケージ @mlc-ai/web-llm。WebGPUを利用するブラウザーと対応モデルが必要。独自モデルはMLC形式で統合する。

## 実行条件

- 初回のモデル読み込みにはダウンロードが必要で、時間がかかる場合がある。非同期処理を扱うこと。既定のキャッシュはブラウザーのCache API。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @mlc-ai/web-llm` を実行する。
2. `import { CreateMLCEngine } from "@mlc-ai/web-llm";` を追加する。
3. `const engine = await CreateMLCEngine("Llama-3.1-8B-Instruct-q4f32_1-MLC", { initProgressCallback: console.log });` でモデルを読み込む。

## 変更履歴

- 2026-12-23: 初回登録
