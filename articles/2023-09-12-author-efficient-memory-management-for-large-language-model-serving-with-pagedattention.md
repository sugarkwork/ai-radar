---
name: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
genre: "article"
url: "https://arxiv.org/abs/2309.06180"
published: "2023-09-12"
flags: []
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
risk_notes: ""
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:38:19.891643+00:00"
---

# Efficient Memory Management for Large Language Model Serving with PagedAttention

## テーマ

- LLMサービングで大きなメモリ負荷となるKV cacheの管理を扱う研究論文。OSの仮想メモリとページングに着想を得たPagedAttentionを提案し、その上にvLLMを構築したと論文は説明する。

## 著者の主張

- 論文の要旨では、PagedAttentionによりKV cacheメモリの無駄をほぼなくし、リクエスト間でKV cacheを共有できると述べている。著者らの評価では、比較対象システムと同程度のレイテンシで、対象とした一般的なLLMのスループットが2〜4倍になったと報告している。この数値は論文内の評価報告であり、独立した実測値として確認したものではない。

## 裏取り・注意点

- arXivの一次資料でタイトル、著者、2023-09-12の投稿日、要旨の内容を確認。投稿本文は、この論文を読むことをPagedAttentionの学習経路として挙げている。投稿の他の段階（推論サーバー実装、バッチング、スケジューラー、GPU最適化、負荷試験、分散推論など）すべてをこの論文が手順付きで説明するという意味ではない。論文の効果・評価値は著者らの記述として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://arxiv.org/abs/2309.06180

## 変更履歴

- 2026-12-14: 初回登録
