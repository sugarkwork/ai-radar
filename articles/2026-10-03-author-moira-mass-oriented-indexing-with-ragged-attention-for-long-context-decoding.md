---
name: "MOIRA: Mass-Oriented Indexing with Ragged Attention for Long-Context Decoding"
genre: "article"
url: "https://arxiv.org/abs/2610.04313"
published: "2026-10-03"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122480816433377340"]
fetched_at: "2026-12-22T10:37:38.051203+00:00"
---

# MOIRA: Mass-Oriented Indexing with Ragged Attention for Long-Context Decoding

## テーマ

- 長いコンテキストでのLLMデコードにおけるKV cache読み出しを、attention massに基づく適応的なページ選択で疎にする手法 MOIRA を提案する論文。

## 著者の主張

- 著者らは、各リクエスト・層・KV head・ステップについて、推定attention massが設定値γに達する最小のページ集合を残し、ページリスト長の違いに応じてスレッドブロックが仕事量を決めるself-planning attentionを導入したと述べる。論文の報告では、H200上のRULER 128kコンテキストでγ=0.99の場合、dense accuracyを保ちながらページの約30%を読み、dense FA3比で出力トークン時間を2.2–2.5倍短縮。γ=0.98では2.7倍短縮し、精度差はノイズ範囲内、負荷の高いサービングでスループット最大51%増としている。これらは論文著者による評価報告であり、独立した再現結果ではない。

## 裏取り・注意点

- 論文本文では、training-freeの疎デコード経路をvLLM向けに提案し、CUDA graph内で処理する設計を説明している。ここでは論文記事自体を対象としており、配布物や実機での動作は確認していない。性能値と精度に関する記述は著者の実験条件下での報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文: https://arxiv.org/abs/2610.04313

## 変更履歴

- 2026-12-22: 初回登録
