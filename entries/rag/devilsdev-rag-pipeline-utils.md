---
name: "rag-pipeline-utils"
genre: "rag"
url: "https://github.com/DevilsDev/rag-pipeline-utils"
repo: "DevilsDev/rag-pipeline-utils"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2025-04-13"
updated: "2026-12-31"
forks: 0
open_issues: 6
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 26430
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる4.6.1の文分割による検証変更と、国別金額の取り違えが通過する例は、提示されたREADME抜粋では確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/danny0dong/status/2138425532484341847"]
fetched_at: "2026-12-31T10:22:30.229441+00:00"
---

# rag-pipeline-utils

## 出来ること

- READMEによると、RAGパイプラインの回答に根拠 passage と文単位の引用を付け、根拠性スコアを計算できます。READMEは、回答中の数値が出典に含まれるか、出典と矛盾する否定表現がないかの確認も機能として説明しています。

## 目的・背景

- 投稿者は、根拠中に数字が存在しても、適用対象や期間の取り違えを検出できないことがあると説明しています。投稿者によれば、4.6.1では文中の主張を個別に照合する変更が入りましたが、国ごとの金額を入れ替える例はなお通過する可能性があります。これらのバージョン固有の説明は提示されたREADME抜粋では確認できていません。

## 依存関係

- READMEには、組み込みTF-IDF埋め込み器とインメモリ検索器を使うオフライン例があります。OpenAI、Anthropic、Cohere、Ollamaなどの接続機能も記載されています。オプションのpeer dependencyは利用する機能ごとに必要です。

## 実行条件

- README記載ではNode.js 22以降が必要です（2.xはNode.js 18以降）。CommonJS、ESM、TypeScript宣言を含み、Cloudflare Workersやエッジランタイム向けの利用方法も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は `npm install @devilsdev/rag-pipeline-utils` で導入し、文書を `LocalEmbedder` で学習・埋め込み、`MemoryRetriever` に格納してから `createRagPipeline({ embedder, retriever })` を作成し、`pipeline.run({ query })` を呼び出すものです。LLMを設定しない例では検索結果を返し、回答は `null` です。

## 変更履歴

- 2026-12-31: 初回登録
