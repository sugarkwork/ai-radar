---
name: "Noise-Stable Attention: A Boolean Fourier-Analytic View of Relation Selection in Vision Transformers"
genre: "article"
url: "https://arxiv.org/abs/2612.41986"
published: "2026-12-25"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2137869294545367402"]
fetched_at: "2026-12-29T12:52:08.856525+00:00"
---

# Noise-Stable Attention: A Boolean Fourier-Analytic View of Relation Selection in Vision Transformers

## テーマ

- Vision Transformerのquery–key関係のマスクをブール関数として扱い、関係のランダム除去と予測の一致を使う正則化を解析する論文。親トークンのattentionに基づいて子トークン間の関係の除去確率を調整するNSA-Hも提案する。

## 著者の主張

- 著者らは、元の予測との一致を求める損失と、ノイズを加えた2回の予測の一致を求める損失を比較している。ImageNet-1Kで事前学習済みDeiT-SをNSA-Hで微調整した実験では、各queryが上位4つの関係だけを残す場合の精度が45.9%から57.3%に上がり、全attentionでの精度は維持されたと報告している。

## 裏取り・注意点

- arXiv掲載の論文本文と実験結果を確認した。数値は著者らの報告であり、独立実測ではない。論文はIEEE誌に投稿中と記載されている。実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文概要](https://arxiv.org/abs/2612.41986)、[論文本文 v1](https://arxiv.org/html/2612.41986v1)

## 変更履歴

- 2026-12-29: 初回登録
