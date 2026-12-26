---
name: "GASPACHO: Gaussian Splatting for Controllable Humans and Objects"
genre: "3d-motion"
url: "https://arxiv.org/abs/2503.09342"
published: "2025-03-12"
flags: ["unverified"]
risk_notes: "論文著者が記述した手法・評価結果であり、ここでは独立した実機再現や効果測定を確認していない。実用性・再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133117426468331804"]
fetched_at: "2026-12-26T04:04:49.876708+00:00"
---

# GASPACHO: Gaussian Splatting for Controllable Humans and Objects

## テーマ

- 複数視点のRGB動画から、人と相互作用する物体をそれぞれ独立にアニメーション可能なGaussian集合として再構成するGASPACHOの研究論文。

## 著者の主張

- 著者らは、物体Gaussianの属性を物体表面に結び付けた正準2Dマップとして学習し、各要素が見えている範囲だけを監督する合成・遮蔽誘導損失と、Gaussian空間で人と物体の接触関係を正則化する制約を導入したと説明している。BEHAVE、NeuralDome、DNA-Renderingで評価し、異なる姿勢や視点での人・物体の相互作用を制御して描画できると報告している。これらは論文中の著者の説明・評価結果。

## 裏取り・注意点

- arXivの書誌情報で初回投稿日を確認。論文要旨に複数視点RGB動画、別個のGaussian集合、正準2Dマップ、可視性を考慮した損失、接触制約、および3つの評価データセットが記載されている。手法の独立再現や実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文: https://arxiv.org/abs/2503.09342

## 変更履歴

- 2026-12-26: 初回登録
