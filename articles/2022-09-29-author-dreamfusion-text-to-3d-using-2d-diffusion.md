---
name: "DreamFusion: Text-to-3D using 2D Diffusion"
genre: "3d-motion"
url: "https://arxiv.org/abs/2209.14988"
published: "2022-09-29"
flags: ["unverified"]
risk_notes: "実用性・再現性は独立に未確認。生成品質や再照明の結果は著者の報告に基づく。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133955454518657327"]
fetched_at: "2026-12-23T09:54:31.653665+00:00"
---

# DreamFusion: Text-to-3D using 2D Diffusion

## テーマ

- テキストから3Dシーンを生成する研究。Score Distillation Sampling（SDS）を使い、ランダムに初期化したNeRFを最適化する。

## 著者の主張

- Poole、Jain、Barron、Mildenhallは、Imagenを使ってランダムな視点のレンダリングをテキストに整合させる手法を提案した。生成したシーンは別の角度から表示でき、照明の変更や他のシーンへの配置も可能と報告している。

## 裏取り・注意点

- 論文要旨と著者のプロジェクトページで、2D拡散モデルによるNeRFの最適化と再照明の説明を確認した。著者はSDSに加えて形状改善のための正則化と最適化手法を使用している。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [原論文（arXiv）](https://arxiv.org/abs/2209.14988) / [著者のプロジェクトページ](https://dreamfusion3d.github.io/)

## 変更履歴

- 2026-12-23: 初回登録
