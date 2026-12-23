---
name: "LFM3-1.7B-DSpark-GGUF"
genre: "model-serving"
url: "https://huggingface.co/LiquidAI/LFM3-1.7B-DSpark-GGUF"
model: "LiquidAI/LFM3-1.7B-DSpark-GGUF"
license: "other"
downloads: 827
likes: 14
created: "2026-12-17"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "投稿者の8GB VRAM向けという推算は公式カードで確認できず、8GB環境での実測も示されていない。速度の記載はM5 Maxでの12件の小規模確認であり、ベンチマークではない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ren_ai_coach/status/2135524701619327309"]
fetched_at: "2026-12-23T00:04:55Z"
---

# LFM3-1.7B-DSpark-GGUF

## 出来ること

- LiquidAIの公式モデルカードは、LFM3-1.7B用のDSparkドラフターをGGUF形式で提供し、llama.cppで利用できると説明している。カード記載のM5 Maxでの小規模確認では、F16ターゲットにQ4_0ドラフターを組み合わせたgreedy decodingで128から239 tokens/sとなり、ドラフターなしと同じ出力だった。これは配布者による報告で、独立した実測ではない。

## 目的・背景

- 公式カードによると、このドラフターは計算資源がより限られた端末向けに、LFM3-1.7B-DFlash2の代替として提供されている。

## 収録ファイル

- 公式カード掲載のファイルはBF16（664 MB）、Q8_0（357 MB）、Q4_K_M（200 MB）、Q4_0（193 MB）の4種類。

## 実行条件

- 公式カードではllama.cpp 1.2.0での確認を記載し、F16のLFM3-1.7BターゲットとDSpark Q4_0ドラフターを組み合わせる例を示している。投稿にある8GB VRAM目安はカードで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例：`llama-server -m LFM3-1.7B-F16.gguf -md LFM3-1.7B-DSpark-Q4_0.gguf --spec-draft-n-max 9`。ターゲットファイルはLFM3-1.7B-GGUFから用意する旨が記載されている。

## 変更履歴

- 2026-12-23: 初回登録
