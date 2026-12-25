---
name: "Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering"
genre: "rag"
url: "https://arxiv.org/abs/2612.25581"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/CsIR_papers/status/2133500169253495046"]
fetched_at: "2026-12-25T05:56:01.183470+00:00"
---

# Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering

## テーマ

- Omala Koralage、Damiano Spina による、不確実性に応じて検索する SeaKR に文単位のフィルタリングを組み込む研究。WPSF は各検索結果内で文を選別し、CPSF は複数の検索結果をまとめて文を選ぶ。

## 著者の主張

- 著者は WPSF で各文と質問の BART 埋め込みのコサイン類似度を計算し、0.3 未満の文を除去した。CPSF では全検索結果の文から類似度上位5文を連結した。HotpotQA と 2WikiMultiHopQA の開発セットでは、WPSF は CPSF に対して一部の指標で統計的に有意な差を示した。両方式とも未フィルタリングの SeaKR との差は有意ではなかった。

## 裏取り・注意点

- 論文本文の実験設定と表2を確認。実験には LLaMA-2-Chat 7B、Elasticsearch の Okapi BM25、2018年12月の英語版 Wikipedia を使用。各段階で最大3件を検索し、推論は最大5段階。著者によると、フィルタ済み文章を後続段階に保持しないことや最終回答の生成方法の違いが比較に影響しうる。閾値と上位件数は未調整で、結果は開発セットでの予備的な報告。実用性・再現性は独立に未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文 v1（2026-12-15 投稿）。手法は第3節、実装条件は第4.2節、結果は第5節、失敗例と考察は第6節。本文 https://arxiv.org/html/2612.25581

## 変更履歴

- 2026-12-25: 初回登録
