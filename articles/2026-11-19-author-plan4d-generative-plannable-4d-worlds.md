---
name: "Plan4D: Generative Plannable 4D Worlds"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.26516"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "論文の機能・評価の説明は著者らの報告。独立した実機評価や再現性は未確認で、予測された形状・動きの精度は入力とモデル推定に依存する。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124571111568634120"]
fetched_at: "2026-12-27T04:33:18.008304+00:00"
---

# Plan4D: Generative Plannable 4D Worlds

## テーマ

- 観測シーンとテキストで指定した行動から、将来のRGB動画と同期した4D幾何情報を生成するPlan4Dの研究論文。

## 著者の主張

- 著者らは、LongCat-VideoとDepth Anything 3をmodel-stitching構成で接続し、補助DPT headでscene flowを予測すると説明している。同じ潜在系列からRGB、深度、カメラ情報、点群、scene flowを得る設計で、合成・実世界データの実験における性能向上も報告している。これらの効果は論文中の著者報告である。

## 裏取り・注意点

- 論文本文と著者のプロジェクトページで方式・出力の説明を確認。実機での動作や独立再現性は確認していない。生成される形状や動きは予測結果であり、見た目のもっともらしさだけでは幾何の一貫性を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2611.26516
著者のプロジェクトページ: https://fogradio.github.io/plan4d-project/

## 変更履歴

- 2026-12-27: 初回登録
