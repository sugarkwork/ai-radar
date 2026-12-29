---
name: "d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation"
genre: "article"
url: "https://arxiv.org/abs/2612.44293"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2137867213981790710"]
fetched_at: "2026-12-29T13:46:30.314458+00:00"
---

# d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation

## テーマ

- 複数ターンのエージェントタスクに向け、拡散言語モデルの精度と並列デコード効率の両立を目指す学習手法の研究。

## 著者の主張

- 無効な行動に対する報酬を抑える強化学習と、生成軌跡に沿ってより少ない拡散ステップで出力を再現するオンライン自己蒸留を組み合わせる。著者らは、実験でタスク精度を維持しつつ並列性が最大4.4倍向上したと報告している。

## 裏取り・注意点

- 上記の向上は論文著者による実験報告であり、独立実測ではない。公式実装のREADMEにはWebShop、Search、ALFWorldの学習・評価手順があり、学習スクリプトは既定でGPUを4基使用すると記載されている。実用性・再現性は未検証（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文：https://arxiv.org/abs/2612.44293
公式実装README：https://github.com/hao-ai-lab/d3LLM-v2

## 変更履歴

- 2026-12-29: 初回登録
