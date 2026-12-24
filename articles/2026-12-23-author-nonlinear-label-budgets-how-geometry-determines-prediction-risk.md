---
name: "Nonlinear Label Budgets: How Geometry Determines Prediction Risk"
genre: "article"
url: "https://arxiv.org/abs/2612.39003"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "リスクの理論結果と実験結果は論文著者の報告。実験の数値や手法の実用性について、この登録では独立再現・実測をしていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136162644662874451"]
fetched_at: "2026-12-24T18:47:55.576060+00:00"
---

# Nonlinear Label Budgets: How Geometry Determines Prediction Risk

## テーマ

- 初期のk件のラベルを任意に処理し、その後のn−k件は初期データで固定したaffine readoutに通す「nonlinear label budget」制約のもとで、予測リスクがデータ多様体の幾何とpilot件数にどう依存するかを扱う。

## 著者の主張

- 著者らは、既知の滑らかな多様体上のGaussian観測について、pilot-affine推定器のminimax riskが高階微分方向の次元に応じた段階的な値をとり、kが√n程度の境界では曲率に応じた縮小が現れると述べる。手順例として、pilotから多様体上の最近点を求め、微分空間への射影を使ってreadoutを固定する式を提示する。境界付近では平均曲率による補正と法線方向の縮小を加える。既知多様体では二次readoutに第二基本形式の二次項とノイズ平均補正を加える構成も示す。captured-view実験では、matched capacityのfixed readoutsと比較した100物体のper-object平均MSEが16.3%低下したと報告している。

## 裏取り・注意点

- arXiv掲載のv1論文本体で、定理・推定器の式・適用条件と実験報告を確認した。理論の条件は既知のコンパクトで滑らかな多様体やGaussian観測などを含み、一般のデータ設定にそのまま当てはまるとは限らない。16.3%は論文中の実験結果としての著者報告で、独立検証済みの測定値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文: https://arxiv.org/abs/2612.39003 ; https://arxiv.org/html/2612.39003v1

## 変更履歴

- 2026-12-24: 初回登録
