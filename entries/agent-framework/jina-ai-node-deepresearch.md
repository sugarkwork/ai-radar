---
name: "Jina DeepResearch"
genre: "agent-framework"
url: "https://github.com/jina-ai/node-DeepResearch"
repo: "jina-ai/node-DeepResearch"
license: "Apache-2.0"
stars: 5250
language: "TypeScript"
created: "2025-01-26"
updated: "2026-11-13"
forks: 464
open_issues: 57
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 31181
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:21:13.171823+00:00"
---

# Jina DeepResearch

> 出典の確認日時: 2026-11-26 09:20 UTC ～ 2026-11-26 09:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 検索、Webページの読解、推論を繰り返して回答を探すリサーチ用ツールです。READMEによると、長文レポート生成より、深く調べた質問への簡潔な回答を重視しています。

## 目的・背景

- READMEでは、OpenAI・Gemini・Perplexityの「Deep Research」のような長文レポート生成とは目的が異なり、反復的な検索プロセスで適切な回答を見つけることに焦点を当てると説明されています。

## 依存関係

- README記載の構成では、推論にGemini、OpenAI、または構造化出力に対応するローカルLLMを使用し、Web検索と読解にJina Readerを使用します。ローカルLLM接続にはOllamaまたはLM Studioの例があります。

## 実行条件

- Node.js/npmを使う手順として、リポジトリをcloneして`npm install`し、GeminiまたはOpenAIのAPIキーとJina APIキーを設定して`npm run dev $QUERY`を実行します。ローカルLLMではプロバイダー、ベースURL、モデル名などを環境変数で設定します。READMEは開発中で、npmパッケージの利用は現時点で推奨しないと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/jina-ai/node-DeepResearch.git`、`cd node-DeepResearch`、`npm install`の後、利用するLLMのAPIキーと`JINA_API_KEY`を設定し、`npm run dev "調べたい質問"`を実行する流れです。

## 変更履歴

- 2026-12-05: 初回登録
