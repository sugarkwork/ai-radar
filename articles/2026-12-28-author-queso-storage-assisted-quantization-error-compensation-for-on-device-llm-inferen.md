---
name: "QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.44512"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "評価値と性能上の効果は論文著者の報告であり、独立検証は未確認。投稿文のQwen3-4Bの数値は、論文本文の評価設定・表との対応をこの確認では照合できていないため、論文全体の結果として一般化しないこと。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138079919452373097"]
fetched_at: "2026-12-30T10:33:40.008623+00:00"
---

# QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference

## テーマ

- オンデバイスLLM推論で、低ビット量子化に伴う精度低下をストレージ上の量子化残差で補うQUESOの設計。

## 著者の主張

- 著者らは、残差をストレージに保持して先読みし、投機的デコードやブロック拡散の複数トークン処理中に読み込みを重ねる方式を提案。低精度残差量子化、適応的な精度選択、GPU GEMMカーネルを組み合わせると説明している。要旨では投機的デコード時のスループット低下が平均約5%、ブロック拡散時はほぼないと報告。これらは論文著者の主張・評価結果。

## 裏取り・注意点

- arXiv掲載の論文本文に方式と評価の説明がある。投稿文のQwen3-4Bの各数値について、論文の評価条件・表との個別照合は未確認。実装の入手性や独立した再現結果も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと本文: https://arxiv.org/abs/2612.44512

## 変更履歴

- 2026-12-30: 初回登録
