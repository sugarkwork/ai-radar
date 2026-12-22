---
name: "Transformers.js"
genre: "model-serving"
url: "https://github.com/huggingface/transformers.js"
repo: "huggingface/transformers.js"
license: "Apache-2.0"
stars: 16524
language: "JavaScript"
created: "2023-02-13"
updated: "2026-12-21"
forks: 1268
open_issues: 295
commits_30d: 30
commit_cadence: "daily"
commits_90d: 42
size_kb: 125508
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/agenticgirl/status/2134280088233365645"]
fetched_at: "2026-12-21T19:54:24.970638+00:00"
---

# Transformers.js

## 出来ること

- 公式READMEによると、Transformers.jsはONNX Runtimeを使い、ブラウザーで事前学習済みモデルを実行するJavaScriptライブラリ。自然言語処理（分類、質問応答、要約、翻訳、文章生成など）、画像分類・物体検出・セグメンテーション・深度推定、音声認識・音声分類・音声合成、埋め込みなどのタスクを列挙している。モデルやタスクの対応状況は対応一覧に従う。

## 目的・背景

- 公式READMEは、サーバーを用意せずブラウザーでTransformersを実行できること、Python版に近いpipeline APIで既存コードから移行しやすいことを説明している。これは公式READMEの説明であり、個別環境での性能や実用性を独立に検証した結果ではない。

## 依存関係

- 公式READMEにはONNX Runtimeを使うとある。NPM経由では `@huggingface/transformers` を導入する。モデルと事前コンパイル済みWASMバイナリは既定でホストされたものを使う設定として説明されている。

## 実行条件

- 公式READMEの説明では、ブラウザーの既定実行先はWASM経由のCPUで、`device: 'webgpu'` を指定するとWebGPUを利用できる。READMEはWebGPU APIが多くのブラウザーで実験的だと注意している。モデルごとに利用可能なdtypeは異なる場合があり、READMEに例示された選択肢はfp32（WebGPUの既定）、fp16、q8（WASMの既定）、q4。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例: `npm i @huggingface/transformers` を実行し、JavaScriptで `import { pipeline } from '@huggingface/transformers';`、`const pipe = await pipeline('sentiment-analysis');` としてパイプラインを作成、`await pipe('I love transformers!')` のように入力する。別モデルを使う場合はモデルIDをpipelineの第2引数に渡せる。

## 変更履歴

- 2026-12-22: 初回登録
