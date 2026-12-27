---
name: "Bridging Compute- and Data-Optimal Pretraining"
genre: "article"
url: "https://neurips.cc/virtual/2026/poster/155350"
published: "2026-07-28"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/yuma_1_or/status/2131747526185451649"]
fetched_at: "2026-12-27T09:16:44.350507+00:00"
---

# Bridging Compute- and Data-Optimal Pretraining

## テーマ

- 新規の高品質データが限られる事前学習において、計算資源を新規データと派生データにどう配分するかを扱う論文。

## 著者の主張

- 著者らは、反復や言い換えで作られた派生トークンの有効性を新規トークンと比較する関数ηを導入し、compute-optimalとdata-optimalの条件をつなぐCompute-Data scaling lawsを提案している。Dolma-3を用い、14M〜600Mパラメータのモデルで複数エポックの反復と言い換えを調べたと報告。ηはモデル規模、トークン対パラメータ比、派生データ量に依存し、拡張に伴い飽和すると述べ、学習をcompute-bound、data-bound、model-boundの3領域に分けている。これらは論文著者の報告であり、独立した実測結果としては確認していない。

## 裏取り・注意点

- 著者公開のarXiv一次資料で、要旨、著者、投稿日を確認。実験条件や結果の詳述は論文本文を参照。投稿文の「日本語LLM開発にも参考になりそう」は投稿者の見解で、論文が日本語LLMでの有効性を実証したという意味ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文一次資料: https://arxiv.org/abs/2607.25271

## 変更履歴

- 2026-12-27: 初回登録
