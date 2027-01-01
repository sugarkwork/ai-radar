---
name: "BASIL: Breaking the Autoregressive Bandwidth Limit with Co-Designed Speculative Inference on Edge FPGAs"
genre: "article"
url: "https://arxiv.org/abs/2612.19859"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "論文の数値は著者らの評価報告であり、独立再現は確認していない。投稿文の5.2Wおよび9.1Wという電力値は、確認したarXiv本文の要旨では確認できず、投稿者も推定値と明記しているため、論文の実測値として扱わない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137703009228574817"]
fetched_at: "2027-01-01T09:02:56.246103+00:00"
---

# BASIL: Breaking the Autoregressive Bandwidth Limit with Co-Designed Speculative Inference on Edge FPGAs

## テーマ

- エッジFPGAでのLLM自己回帰デコードにおけるDDR重み読み出しの帯域制約に対し、prefill、DFlashによる並列ドラフト、ターゲットモデル検証を共有トークン処理エンジンに統合するBASILを提案する論文。

## 著者の主張

- 著者らは、投機ブロックサイズをオンチップのトークン並列性に合わせ、各ブロックでモデル重みをDDRから一度読む設計と、量子化ターゲットの軌跡・特徴量に整合させたドラフト学習を説明している。論文要旨ではQwen3-4Bについて、ピークDDR帯域19.2 GB/sでKV260が29.4 tokens/s、ZCU102が40.1 tokens/s、重み読み出しのみを基準とした自己回帰スループット上限比で最大4.33倍と報告。これらは論文に記載された著者らの評価結果。

## 裏取り・注意点

- arXiv本文の実験節には、SpinalHDL実装、Verilatorによる機能シミュレーション、Vivado 2025.1、300 MHz、KV260で8基・ZCU102で16基のトークン処理エンジンを使った条件が記載されている。論文は研究評価の報告であり、ここでは独立再現を確認していない。X投稿の5.2 Wおよび9.1 Wは投稿者が推定値と記している。今回確認した論文要旨・本文から同じ電力値の測定条件は確認できないため、論文の確認済み結果としては記載しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと本文: https://arxiv.org/abs/2612.19859

## 変更履歴

- 2027-01-01: 初回登録
