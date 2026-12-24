---
name: "Sampling by Target-Neighborhood Sensitivity for Accelerated Implicit Neural Representations"
genre: "article"
url: "https://arxiv.org/abs/2612.38443"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136161218708549807"]
fetched_at: "2026-12-24T18:29:18.674485+00:00"
---

# Sampling by Target-Neighborhood Sensitivity for Accelerated Implicit Neural Representations

## テーマ

- Implicit Neural Representations（INR）の学習で、全座標を使う代わりに学習中に有益な座標を動的にサンプリングする手法STaNSを提案する論文。

## 著者の主張

- 著者らは、座標ごとにTaN sensitivityからTaN scoreを計算し、確率的サンプリングで情報量の高い座標を優先すると説明している。音声・画像・形状・NeRF再構成の評価で、既存サンプラーに対してtime-to-qualityを最大23.41%短縮し、全座標学習に対して最大3.74倍の高速化を得たと報告している。これらは論文の著者による報告であり、独立した実測結果ではない。

## 裏取り・注意点

- 論文ページの要旨には、TaN mismatchを局所オフセット位置での目標値と、アンカー座標に基づく現在のINR予測との不一致として定義し、そのオフセットが微小になる際の最悪の一次増加をTaN sensitivityとして扱う説明がある。要旨から確認できるのは手法の概要と著者らの評価報告までで、実装や再現に必要な詳細条件は本文の確認が必要。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。

## 変更履歴

- 2026-12-24: 初回登録
