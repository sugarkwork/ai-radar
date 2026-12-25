---
name: "PhyCAGE: Physically Plausible Compositional 3D Asset Generation from a Single Image"
genre: "3d-motion"
url: "https://wolfball.github.io/phycage/"
published: "2024-11-27"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2136401586276729313"]
fetched_at: "2026-12-25T17:01:54.432832+00:00"
---

# PhyCAGE: Physically Plausible Compositional 3D Asset Generation from a Single Image

## テーマ

- 単一画像から、相互作用する構成要素を個別に表現した3Dアセットを生成する研究手法。

## 著者の主張

- 作者のプロジェクトページによると、入力画像から構成要素の一貫した複数視点画像を生成し、それらを3D Gaussian Splattingで表現する。Physical Simulation-Enhanced Score Distillation Sampling（PSE-SDS）ではSDS損失の勾配を物理シミュレーションの初期速度として使い、Gaussianの位置を物理的に整合する方向へ最適化すると説明している。ページには弾性体と剛体のシミュレーション例も掲載されている。

## 裏取り・注意点

- プロジェクトページと論文要旨で、複数視点画像、3D Gaussian Splatting、物理シミュレーションを使った位置最適化の説明を確認。公開日もarXivの一次資料で確認した。掲載内容は作者による研究手法と実験結果の説明であり、独立した実機検証ではない。通常のゲームエンジン用メッシュや衝突設定への変換、実用上の再現性はこのページから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者のプロジェクトページ: https://wolfball.github.io/phycage/
arXiv論文ページ（公開日確認）: https://arxiv.org/abs/2411.18548

## 変更履歴

- 2026-12-25: 初回登録
