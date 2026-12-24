---
name: "From Uncertain to Safe: Conformal Adaptation of Diffusion Models for Safe PDE Control"
genre: "article"
url: "https://arxiv.org/abs/2502.02205"
published: "2025-02-04"
flags: ["unverified"]
risk_notes: "安全制約の充足や他手法との性能比較は論文著者による評価結果であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136146412794466799"]
fetched_at: "2026-12-24T18:00:59.441970+00:00"
---

# From Uncertain to Safe: Conformal Adaptation of Diffusion Models for Safe PDE Control

## テーマ

- SafeDiffConと呼ぶ、偏微分方程式（PDE）制約下の制御に拡散モデルを用い、安全制約を扱う手法を提案する論文。

## 著者の主張

- 著者らは、conformal predictionで推定した不確実性の分位点を使い、事前学習済み拡散モデルを再重み付けした損失で事後学習する方法を説明している。推論時には、制御目標と不確実性分位点に応じて反復的なガイダンスと微調整を行う。1D Burgers方程式、2D非圧縮性流体、核融合制御の3課題で評価し、すべての安全制約を満たしたのはSafeDiffConのみで、制約を守りながら制御性能も最良だったと報告している。

## 裏取り・注意点

- 手法と評価内容は論文本文に記載されている。安全性や性能に関する結果は著者らの実験報告として扱い、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨、提出履歴、本文へのリンク）: https://arxiv.org/abs/2502.02205

## 変更履歴

- 2026-12-24: 初回登録
