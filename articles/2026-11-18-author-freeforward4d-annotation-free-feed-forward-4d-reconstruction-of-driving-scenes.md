---
name: "FreeForward4D: Annotation-Free Feed-Forward 4D Reconstruction of Driving Scenes"
genre: "3d-motion"
url: "https://arxiv.org/html/2611.24007v1"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "手法と評価値は論文著者の報告であり、独立実測ではない。実用時の動作・再現性は未確認。指定したv1本文ではコードは「公開予定」と記載されている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124254024300200084"]
fetched_at: "2026-12-26T15:41:36.429862+00:00"
---

# FreeForward4D: Annotation-Free Feed-Forward 4D Reconstruction of Driving Scenes

## テーマ

- RGBの複数視点動画から、動的な道路シーンをメートルスケールの4D Gaussian表現として再構成する研究。自動運転シミュレーション向けの新規時刻レンダリングを扱う。

## 著者の主張

- 著者らは、重複する時間窓の幾何予測を単眼メートル深度に合わせて較正し、カメラと物体トラックを共通座標系に登録すると説明している。物体の動きは共有速度とGaussianごとの局所補正で表す。論文の要旨ではWaymoで27.66 dB PSNR、0.836 SSIMを報告し、nuScenesとArgoverse 2へのRGBのみのファインチューニング適用も述べている。これらは論文中の評価条件に基づく著者の報告。

## 裏取り・注意点

- 論文本文には較正、追跡のカメラ間対応付け、階層的な動きモデル、学習損失、Waymoの評価設定が記載されている。実用時の動作や再現性は未確認。指定URLはv1で、本文はコードを公開予定としている。arXivの現行要旨は後続v2としてコードとモデルの公開を記載しているため、v1本文の記述と区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・v1公開日：[arXiv HTML v1](https://arxiv.org/html/2611.24007v1)。版と投稿履歴：[arXiv abstract](https://arxiv.org/abs/2611.24007)。

## 変更履歴

- 2026-12-26: 初回登録
