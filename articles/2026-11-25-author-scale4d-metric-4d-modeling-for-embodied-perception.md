---
name: "SCALE4D: Metric 4D Modeling for Embodied Perception"
genre: "3d-motion"
url: "https://facebookresearch.github.io/rlr_scale4d/scale4d.pdf"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "手法とベンチマーク結果は著者らの報告であり、独立した再現・実機検証は未確認。確認時点で公式READMEはコードとモデル重みが法務最終確認中としており、実用・再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131584842030621151"]
fetched_at: "2026-12-27T13:20:48.747284+00:00"
---

# SCALE4D: Metric 4D Modeling for Embodied Perception

## テーマ

- SCALE4Dによる具身知覚向けのメートル単位4D推定。単一または同期した複数視点の動画を入力し、任意でカメラ校正情報を利用して、点の3D位置・軌跡などを推定する研究。

## 著者の主張

- 著者らは、動画を一度エンコードした後、画素位置と時刻を指定する点クエリで3D位置を求められると説明している。カメラ条件付けあり・なしの推論を同一モデルで扱い、カメラ条件付き教師の予測でRGBのみの生徒を学習する自己学習方式も提示。論文ではベンチマーク評価と、学習時の最大3視点を超える視点数へのゼロショット一般化を報告している。

## 裏取り・注意点

- 公式プロジェクトページと技術レポートで、入力構成、点・時刻クエリ、予測対象、自己学習方式および評価内容を確認。性能値や効果は著者らの報告として扱う。公式GitHub READMEによると、コードとモデル重みは確認時点で法務最終確認中。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 技術レポート: https://facebookresearch.github.io/rlr_scale4d/scale4d.pdf
公式プロジェクトページ: https://facebookresearch.github.io/rlr_scale4d/
論文公開日: https://arxiv.org/abs/2611.35119
公式GitHub README: https://github.com/facebookresearch/rlr_scale4d

## 変更履歴

- 2026-12-27: 初回登録
