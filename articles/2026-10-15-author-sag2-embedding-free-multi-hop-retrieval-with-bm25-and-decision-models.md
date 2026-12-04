---
name: "SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and Decision Models"
genre: "rag"
url: "https://arxiv.org/abs/2610.22588"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "Recall値や費用比較は論文著者らが記載した実験結果であり、独立に再現確認していない。評価はMuSiQue、2WikiMultiHopQA、HotpotQAの各1,000問サブセット等に基づく。投稿元Xの投稿本文は今回確認できていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ganfanren_ai/status/2120017344625832308"]
fetched_at: "2026-12-04T11:34:49.425590+00:00"
---

# SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and Decision Models

## テーマ

- マルチホップ検索で、途中で得た証拠を次の検索に生かす方式。論文は、永続データ構造をSQLiteの語彙索引とし、BM25で候補を取得し、決定モデルで質問・取得済み文脈に対する候補の証拠価値を評価するSAG2を提案する。

## 著者の主張

- 著者らによれば、上位候補の用語を動的に活性化して未訪問の文章を検索し、段階的に証拠をたどる。MuSiQue、2WikiMultiHopQA、HotpotQA各1,000問の評価ではRecall@10がそれぞれ86.62%、97.43%、99.00%で、比較対象中最高だったと報告する。EnterpriseRAG-Benchでは文書Recall@10が81.12%。これらは論文内の実験報告である。

## 裏取り・注意点

- arXivの要旨と本文で、SQLite索引、モデルを使わない索引作成、動的な用語展開、評価数値を確認した。論文はarXiv上で2026-10-15提出、2026-11-10改訂のv2。評価値や費用比較の独立再現は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.22588
本文(v2): https://arxiv.org/html/2610.22588v2

## 変更履歴

- 2026-12-04: 初回登録
