---
name: "Pantin: Predicting 3D Articulations From Continuous Representations"
genre: "article"
url: "https://arxiv.org/abs/2612.27679"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133970549332197377"]
fetched_at: "2026-12-23T09:46:01.572011+00:00"
---

# Pantin: Predicting 3D Articulations From Continuous Representations

## テーマ

- 単一の静的3D形状から剛体部品、関節軸、可動範囲を推定する研究。3Dアセットの関節構造設計や動作設定の参考になる。

## 著者の主張

- 学習時には同一物体の異なる姿勢を対比学習に使用し、一緒に動く表面点の特徴を近づける。推論時は単一形状の特徴をクラスタリングして部品を求め、twist場から関節を、barrier関数のゼロ交差から可動限界を推定する。著者はGaussian splat由来の点群にも再学習なしで適用したと報告している。

## 裏取り・注意点

- 主な比較では正解の部品数を与える。著者は部品数を自動推定する条件も掲載している。静的形状だけでは引き出しと蝶番付き扉の区別が曖昧な場合があり、小さな部品の関節も見落としやすいと報告されている。評価結果は著者による報告で、独立再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文 https://arxiv.org/abs/2612.27679 ｜著者のプロジェクトページ https://lmartinez2001.github.io/pantin/

## 変更履歴

- 2026-12-23: 初回登録
