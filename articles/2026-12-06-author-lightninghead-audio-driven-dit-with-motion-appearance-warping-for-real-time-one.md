---
name: "LightningHead: Audio-Driven DiT with Motion-Appearance Warping for Real-Time One-Shot Portrait Animation"
genre: "3d-motion"
url: "https://arxiv.org/html/2612.19132v1"
published: "2026-12-06"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2138711795053494545"]
fetched_at: "2027-01-01T07:29:18.190972+00:00"
---

# LightningHead: Audio-Driven DiT with Motion-Appearance Warping for Real-Time One-Shot Portrait Animation

## テーマ

- LightningHeadは、1枚の参照ポートレートと音声から、発話中および聞き手側の反応を含むポートレート動画を生成する研究手法。論文は、音声条件付きDiTでフレーム全体ではなく低次元のモーション潜在表現を予測し、別のワーピングモデルで画像化する構成を説明している。

## 著者の主張

- 著者らは、motion-appearance warping、短い音声チャンク間の文脈を扱うContextual Audio Queuing（CAQ）、モーション潜在空間で音声と口の同期を学習する損失を提案している。HDTFとLightningBenchで評価し、最適化パイプラインでNVIDIA L4上27.4 FPS、RTX 4090上124.7 FPSを報告している。これらは論文中の著者報告であり、独立した再現結果ではない。

## 裏取り・注意点

- 一次資料本文には方式、学習構成、評価セットアップ、比較・アブレーション結果の記載がある。論文の説明に基づく知識記事として採用する。公開配布物や一般利用向けの実装手順、環境要件、ライセンスはこの資料から確認できず、論文中の速度や品質を別環境で再現できるかも未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文本文（v1）。

## 変更履歴

- 2027-01-01: 初回登録
