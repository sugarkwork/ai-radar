---
name: "Qwen3-Reranker-0.6B"
genre: "rag"
url: "https://huggingface.co/Qwen/Qwen3-Reranker-0.6B"
model: "Qwen/Qwen3-Reranker-0.6B"
license: "apache-2.0"
downloads: 979695
likes: 449
created: "2025-05-29"
updated: "2026-04-16"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:38:53.658191+00:00"
---

# Qwen3-Reranker-0.6B

## 出来ること

- 検索クエリと候補文書の組を採点し、関連度に応じて並べ替えるテキスト reranking モデル。モデルカードには、Sentence Transformers の CrossEncoder による採点・ランキング例と、TransformersおよびvLLMでの利用例が掲載されています。カードは検索、コード検索、分類、クラスタリング、bitext miningなどをシリーズの用途として挙げています。

## 目的・背景

- Qwen3 Embeddingシリーズのrerankingモデルです。投稿者は企業知識ベースの検索精度向上用途として紹介しています。これは投稿者の用途説明であり、特定の社内データでの効果を確認したものではありません。

## 収録ファイル

- Hugging Faceのモデルリポジトリにモデル重み（safetensors）、tokenizer関連ファイル、設定ファイル、README.mdなどが掲載されています。

## 実行条件

- モデルカードは0.6Bパラメータ、コンテキスト長32k、対応言語100+と記載しています。Transformers例では transformers>=4.51.0 が必要とされ、Sentence TransformersおよびvLLMの使用例もあります。具体的な必要メモリや推奨ハードウェアはモデルカード上で確認できた範囲では特定されていません。

対応言語: モデルカードは対応言語を100+と記載。個別の言語一覧および各言語での対応範囲はこのカード記載からは特定できない。（出典: https://huggingface.co/Qwen/Qwen3-Reranker-0.6B）
日本語対応: 日本語を含む100以上の言語に対応するとモデルカードは総称的に記載しているが、このページで個別言語一覧は確認できず、日本語固有の性能条件も確認できない。（出典: https://huggingface.co/Qwen/Qwen3-Reranker-0.6B）

## 使い方

- モデルカードのSentence Transformers例では `CrossEncoder("Qwen/Qwen3-Reranker-0.6B")` でロードし、`predict([(query, document), ...])` または `rank(query, documents)` を使います。既定の指示文はウェブ検索クエリ向けで、`prompts` と `default_prompt_name` によりタスク別の指示へ変更できます。カードは多言語の指示文について英語で書くことも勧めています。

## 変更履歴

- 2026-12-27: 初回登録
