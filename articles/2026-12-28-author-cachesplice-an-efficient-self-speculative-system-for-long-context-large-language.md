---
name: "CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.45583"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2138551482559377842"]
fetched_at: "2026-12-31T11:48:21.529293+00:00"
---

# CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference

## テーマ

- 長文脈LLM推論でGPUメモリとデコード速度のボトルネックになるKVキャッシュを、低ビットキャッシュと残差情報を組み合わせて扱う自己投機的推論システム。

## 著者の主張

- 論文は、2または4ビットのKVキャッシュをGPUに置いてドラフト生成し、補完する残差ビットをホストメモリに置く方式を説明する。検証時には重要なエントリだけ残差を取得して低ビット値に組み合わせ、残りは低ビットのまま扱う。著者らはA100で評価し、vLLM比でGPU内KVキャッシュを最大5.5倍削減、デコードスループットを最大3.3倍向上させ、フル精度推論と同等の精度を得たと報告している。これらは論文中の著者による評価結果で、独立した再測定ではない。

## 裏取り・注意点

- arXivの論文本文に方式と評価結果の記述がある。最大5.5倍の削減は約82%の削減に相当し、投稿文の「最大約82%」と整合する。スループット最大3.3倍も論文の要旨に記載されている。性能と精度の記述は論文の評価条件における著者の報告であり、別環境での再現性や実用性能はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv: CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference — https://arxiv.org/abs/2612.45583

## 変更履歴

- 2026-12-31: 初回登録
