---
name: "Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding"
genre: "article"
url: "https://arxiv.org/abs/2612.39087"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2137377244318216200"]
fetched_at: "2026-12-28T22:48:33.066336+00:00"
---

# Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding

## テーマ

- DraftPortは、既存のDFlashドラフターを別のターゲットLLMに再利用するための適応手法。ターゲットの隠れ状態をアフィン写像でドラフターが学習した表現空間へ対応付け、トークナイザーが異なる場合は文字列上のトークン終端位置を使って対応を取る。

## 著者の主張

- 著者らは、Qwen3-4B用DFlashをMinistral-3-14Bへ適応し、追加のドラフター学習なしで平均2.60倍（greedy decoding）、2.33倍（stochastic sampling）の速度向上を報告。Ministral-3-14Bの比較実験では、適応に75.7 GPU分、同程度の速度向上にスクラッチ学習で約110 GPU時間を要し、適応の計算量は約87分の1と報告している。これらは論文中の評価結果であり、一般の環境での性能保証ではない。

## 裏取り・注意点

- 論文の付録では、適応の75.7分はRTX A6000での計測（応答生成39.8分、隠れ状態抽出6.4分、写像計算29.6分）と説明される。速度評価はRTX A6000、バッチサイズ1で行い、評価時のthinking modeは無効。論文はarXiv掲載の研究報告で、ここでは独立した再現実験を行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [arXiv:2612.39087](https://arxiv.org/abs/2612.39087)

## 変更履歴

- 2026-12-28: 初回登録
