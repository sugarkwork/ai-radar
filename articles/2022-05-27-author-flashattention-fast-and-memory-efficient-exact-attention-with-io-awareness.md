---
name: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
genre: "article"
url: "https://arxiv.org/abs/2205.14135"
published: "2022-05-27"
flags: ["unverified"]
risk_notes: "速度・品質の数値は論文著者らが記載した評価結果であり、今回独立に再測定していない。実用環境での効果は条件により異なる。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:38:21.844887+00:00"
---

# FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

## テーマ

- 長い系列で自己注意の計算・メモリ負荷が増える問題に対し、GPUメモリ階層を考慮したexact attention手法を解説する論文。

## 著者の主張

- 著者らは、tilingでGPUのHBMとオンチップSRAM間の読み書きを減らすFlashAttentionを提案し、特定のSRAMサイズ範囲でHBMアクセス量が最適になると論じている。

## 裏取り・注意点

- 論文要旨にはBERT-large、GPT-2、Long Range Arenaでの速度向上や長い系列での評価結果が記載されている。これらは著者らの論文内報告で、独立した実測としては確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。初回投稿日は2022-05-27。

## 変更履歴

- 2026-12-14: 初回登録
