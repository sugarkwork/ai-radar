---
name: "FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning"
genre: "article"
url: "https://arxiv.org/abs/2307.08691"
published: "2023-07-17"
flags: ["unverified"]
risk_notes: "論文の実測値はA100上の評価およびGPT形式モデルの学習に関する報告。個別のLLM推論サーバーで同等の効果が得られるかは、この資料からは確認できない。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:38:52.207719+00:00"
---

# FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning

## テーマ

- GPUでのTransformer attention計算を高速化するFlashAttention-2の論文。

## 著者の主張

- 著者は、FlashAttentionの効率を制限する要因としてGPU thread block間・warp間の仕事の分割を挙げ、非行列積演算の削減、単一headでも複数thread blockへ計算を分割する方法、warp間の仕事の再配置を提案している。論文ではFlashAttention比で約2倍の速度、A100で理論上の最大FLOPs/sの50〜73%を報告し、GPT形式モデルの学習ではA100あたり最大225 TFLOPs/s（モデルFLOPs利用率72%）を報告している。これらは論文著者による評価結果であり、個別環境での独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで著者、公開日、要旨を確認。本文の評価値はA100およびGPT形式モデルの学習条件に関する報告で、推論サーバーにおける効果を直接保証するものではない。元投稿の「推論システムを自作して学ぶ」という段階的な進め方は投稿者の提案であり、本論文に記載された手順としては扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tri Dao, “FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning,” arXiv:2307.08691, 2023-07-17. https://arxiv.org/abs/2307.08691

## 変更履歴

- 2026-12-14: 初回登録
