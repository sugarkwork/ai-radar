---
name: "FlexVSR: Continuous-Scale Super-Resolution for Streaming Video Generation"
genre: "article"
url: "https://arxiv.org/html/2611.26178v1"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124631510862954713"]
fetched_at: "2026-12-27T05:46:52.711183+00:00"
---

# FlexVSR: Continuous-Scale Super-Resolution for Streaming Video Generation

## テーマ

- ストリーミング動画超解像で、固定倍率のモデルを任意の出力スケールへ拡張する方法。論文はReLSA（Refined Latent Scale Adaptation）という潜在アダプターを提案し、目標グリッドに合わせた潜在表現を構成・補正して、凍結した動画超解像DiTへ渡す。

## 著者の主張

- 論文によると、ReLSAは1.5×と2×で学習され、テストした1.2×から2.2×の未学習スケールにも一般化した。学習可能パラメーター数は0.274M、Stage 2の適応コストは7.3 H100 GPU-hoursと報告されている。いずれも論文内の著者報告で、独立実測ではない。

## 裏取り・注意点

- 一次資料には、凍結した特徴抽出器・SR DiT・VAEを使う学習手順と、推論時に未来フレーム参照を加えない構成が記載されている。実験結果は論文記載のベンチマーク条件に基づく。実用環境での動作や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- FlexVSR論文（arXiv:2611.26178v1）。方式、学習条件、パラメーター数、適応コスト、実験に関する記述は、論文に示された著者の報告として整理。

## 変更履歴

- 2026-12-27: 初回登録
