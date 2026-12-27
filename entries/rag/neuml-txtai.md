---
name: "txtai"
genre: "rag"
url: "https://github.com/neuml/txtai"
repo: "neuml/txtai"
license: "Apache-2.0"
stars: 13906
language: "Python"
created: "2020-08-09"
updated: "2026-12-27"
forks: 1207
open_issues: 36
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 68469
archived: false
flags: ["unverified"]
risk_notes: "元投稿にある「引用付き回答」や「研究アシスタント」としての利用は、提供されたREADME本文では具体的に確認できません。READMEに記載された機能の説明と、実用・再現性の独立確認は区別してください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131253643890340161"]
fetched_at: "2026-12-27T21:14:44.319629+00:00"
---

# txtai

## 出来ること

- 意味検索、LLMオーケストレーション、RAG、ワークフロー、エージェントを構築するためのPython製AIフレームワーク。READMEには、テキスト・文書・音声・画像・動画の埋め込み、疎・密ベクトル検索、グラフ分析、SQL、モデルによる質問応答・分類・文字起こし・翻訳・要約、Web APIとMCP APIが挙げられています。

## 目的・背景

- READMEは、埋め込みデータベースを疎・密ベクトルインデックス、グラフネットワーク、リレーショナルデータベースの組み合わせとして説明し、検索やLLMアプリケーションの知識源に使えるとしています。

## 依存関係

- READMEはPython 3.11以降を挙げ、基盤技術としてHugging Face Transformers、Sentence Transformers、FastAPIを記載しています。必要な追加依存関係は用途に応じて導入すると説明されています。

## 実行条件

- READMEにはpipまたはDockerで起動できるとの記載があります。ローカル実行とコンテナオーケストレーションによる拡張にも触れています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`import txtai`、`txtai.Embeddings()`で埋め込みオブジェクトを作成し、`index([...])`で項目を登録、`search("positive", 1)`で検索します。API例ではYAMLに埋め込みモデルのパスを設定し、`CONFIG=app.yml uvicorn "txtai.api:app"`で起動する手順が示されています。

## 変更履歴

- 2026-12-27: 初回登録
