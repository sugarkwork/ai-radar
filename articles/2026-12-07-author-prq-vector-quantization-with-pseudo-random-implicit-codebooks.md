---
name: "PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks"
genre: "article"
url: "https://arxiv.org/abs/2612.11878"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2136705952795574512"]
fetched_at: "2026-12-26T09:54:04.179768+00:00"
---

# PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks

## テーマ

- LLMの重みをベクトル量子化するPRQ方式。疑似乱数生成器のシードを保存し、推論時にシードからFP4コードベクトルを復元する設計を説明する。

## 著者の主張

- 著者らは、コードブックを保存せずにシードからFP4値を生成できると説明している。論文の5ベンチマーク平均では、BF16が75.4、PRQ-3が74.7、IQ3_XXSが74.0、PRQ-2が70.6、IQ2_XXSが59.9。DGX SparkでNVFP4比最大38%高い生成スループットを報告している。これらは論文著者による評価結果。

## 裏取り・注意点

- 論文本文で、PRQの復元はシードからLCG等で値を生成し、4ビット群をE2M1 FP4として解釈する手順と、ベンチマーク集計条件を確認した。論文の性能値は掲載元の報告であり、独立した再測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（本文・評価表）: https://arxiv.org/html/2612.11878v1

## 変更履歴

- 2026-12-26: 初回登録
