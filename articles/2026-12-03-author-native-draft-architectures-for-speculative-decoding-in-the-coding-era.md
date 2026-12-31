---
name: "Native Draft Architectures for Speculative Decoding in the Coding Era"
genre: "article"
url: "https://arxiv.org/abs/2612.05048"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "性能向上やゼロショット転移は論文著者の報告であり、独立した再現・実機確認は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138472469853868359"]
fetched_at: "2026-12-31T08:33:03.525389+00:00"
---

# Native Draft Architectures for Speculative Decoding in the Coding Era

## テーマ

- コード生成向けの推測的デコーディング用ドラフター Spancast の設計。Grouped State Channel、Null-Key Attention、Masked Parallel Tree Decoding を組み合わせた非Transformer構成を扱う。

## 著者の主張

- 著者は、コードの構造を利用することで既存の学習型・検索型ベースラインより平均受理長を伸ばし、対象モデル間のトークン間レイテンシを下げ、未見の対象モデルにもゼロショット転移すると報告している。

## 裏取り・注意点

- arXiv掲載の論文本文には、Spancastの学習手順とMasked Parallel Tree Decodingによる推論手順がアルゴリズムとして記載されている。ここでは論文に記載された設計・手順を紹介しており、性能に関する記述は著者の実験報告として扱う。独立した再現結果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2612.05048)

## 変更履歴

- 2026-12-31: 初回登録
