---
name: "RoKiFlow: What Rectified Flow Transformers Miss in Text-to-Motion"
genre: "3d-motion"
url: "https://arxiv.org/abs/2609.30761"
published: "2026-09-25"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130014482193682539"]
fetched_at: "2027-01-02T09:28:25.019191+00:00"
---

# RoKiFlow: What Rectified Flow Transformers Miss in Text-to-Motion

## テーマ

- テキストからSMPL身体パラメータ列を生成するRoKiFlowと、動作の時間的一貫性および左右指示への追従を改善する学習設計。

## 著者の主張

- 著者らは、連続フレーム間の相対回転から各関節の角速度・その変化を求め、観測された動きに対する損失として学習する方法を記述している。また、motion tokenはcaptionを参照できる一方、caption tokenはnoisy motionを参照しないattention maskを用いる。論文の評価では、24,543クリップのベンチマーク上で比較対象中のテキスト整合性とfoot skatingが最良で、単一H100上の10秒生成時間は0.68秒と報告されている。これらは論文著者の実験報告であり、独立実測ではない。

## 裏取り・注意点

- 論文のMethodとTraining and inference節に学習損失、attention mask、学習設定および長尺生成手順が記載されている。学習窓は8秒で、長い要求では各sampling stepで2秒重なる窓を切り出し、予測を重複部分で線形blendして共通trajectoryを更新する。手順・効果の根拠は論文本文。ここで独立した再現や実用確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（v3）。初回投稿日は2026-09-25、最終改訂は2026-12-04。技術記述: “motion tokens read the caption in every block, while text tokens are refined only by text.”

## 変更履歴

- 2027-01-02: 初回登録
