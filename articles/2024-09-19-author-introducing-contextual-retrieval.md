---
name: "Introducing Contextual Retrieval"
genre: "rag"
url: "https://www.anthropic.com/research/contextual-retrieval"
published: "2024-09-19"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:27:22+00:00"
---

# Introducing Contextual Retrieval

## テーマ

- RAGの検索精度を改善するContextual Retrieval。チャンクごとに文書全体に基づく説明的な文脈を付加してから、埋め込みとBM25の索引を作る方法を解説する。

## 著者の主張

- Anthropicは、評価した設定において、Contextual EmbeddingsとContextual BM25の併用でtop-20チャンクの検索失敗率が49%低下し、再ランキングも加えると67%低下したと報告している。これは記事内のAnthropicによる評価結果であり、利用者の環境での効果を保証するものではない。

## 裏取り・注意点

- 公式記事では、文書を通常数百トークン以下のチャンクに分割し、文書全体と対象チャンクをClaude 3 Haikuに渡して短い文脈を生成し、その文をチャンクの前に付けて埋め込みとBM25索引を作る手順を示している。チャンク境界、埋め込みモデル、文脈生成プロンプト、検索件数が検討事項として挙げられている。再ランキングの構成例では初期検索上位150件から上位20件を選ぶ。評価結果は記事に記載されたデータセットや設定に依存し、記事も利用環境で評価するよう勧めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Introducing Contextual Retrieval」

## 変更履歴

- 2026-12-24: 初回登録
