---
name: "SLA-IF: Low-Precision Sparse-Linear Attention for Video Generation"
genre: "video-gen"
url: "https://arxiv.org/abs/2612.48284"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "性能値は著者らが単一のNVIDIA B200 GPUで行った評価の報告で、独立実測ではない。著者らは実装の公開予定を記載しているが、確認した資料では公開済み実装を確認できず、手元での再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2138914624426913870"]
fetched_at: "2027-01-02T02:26:47.834940+00:00"
---

# SLA-IF: Low-Precision Sparse-Linear Attention for Video Generation

## テーマ

- Wan2.1-T2V-14Bの低精度動画生成におけるSparse-Linear Attentionのカーネル設計と、周辺の線形層を含むデータ移動・量子化処理の最適化。

## 著者の主張

- 論文では、128行のクエリブロックを2つの64行スライスに分け、選択済みのキー・バリューと量子化メタデータを共有しながら、各行のsoftmax状態は独立に保つ設計を説明している。FP8確率値のペア変換・パッキングや不要な再スケーリングの省略も記載されている。著者らの評価では、Wan2.1-T2V-14B、720p、81フレーム、3サンプリングステップの生成時間はTurboDiffusion INT8構成の21.70秒に対してSLA-IF全体で7.78秒（2.79倍）。評価は単一のNVIDIA B200 GPUで実施したと報告されている。

## 裏取り・注意点

- arXiv掲載の論文本文で設計と評価条件を確認。速度値および品質評価は論文著者の測定報告で、独立した実測結果ではない。論文は実装を公開する予定としているが、今回確認した資料では公開済み実装を確認できず、記載手順の実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SLA-IF論文（arXiv:2612.48284v1）。アブストラクト、カーネル設計（4章）、評価条件・結果（6章）を参照。

## 変更履歴

- 2027-01-02: 初回登録
