---
name: "Decoding Looped Transformers Better for (Almost) Free"
genre: "article"
url: "https://arxiv.org/abs/2610.02185"
published: "2026-10-01"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2125388542201499822"]
fetched_at: "2026-12-04T11:31:22.405226+00:00"
---

# Decoding Looped Transformers Better for (Almost) Free

## テーマ

- ループ型Transformerが反復計算の途中で得る予測を利用するデコーディング手法 LoopCD を提案する研究。

## 著者の主張

- 著者らは、外部モデルや追加学習を使わず、最終反復の予測と途中反復の予測を対比してトークン選択を導く方法を説明している。logit空間で追加の出力パスを使う LoopCD-Logits と、隠れ状態を使い出力計算の追加を要しない LoopCD-Hidden を提示。論文の要旨では、4種類のループ型Transformerで評価し、例としてAIME 2024およびHumanEvalのpass@1向上、反復回数を半減させた際の順伝播FLOPs削減を報告している。これらは論文著者による実験結果の報告。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、公開日、要旨を確認。ベンチマーク数値は論文要旨に記載された著者の報告として紹介しており、ここでは独立に再現・検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.02185

## 変更履歴

- 2026-12-04: 初回登録
