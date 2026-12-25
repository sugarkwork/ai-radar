---
name: "PROLA: Principal-Orthogonal Low-rank Adaptation for Predictive Spatiotemporal Weather Downscaling"
genre: "article"
url: "https://arxiv.org/abs/2611.11318"
published: "2026-11-08"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123431102559719430"]
fetched_at: "2026-12-25T03:55:38.832346+00:00"
---

# PROLA: Principal-Orthogonal Low-rank Adaptation for Predictive Spatiotemporal Weather Downscaling

## テーマ

- 気象基盤モデルの時空間ダウンスケーリングとパラメータ効率の高い追加学習。論文では、粗い過去の気象場から将来の高解像度場を予測するPSWDを定式化する。空間・時間の各段階で数値的な初期推定を作り、学習可能な残差ヘッドで補正する。PROLAは低ランク予算を事前学習済み重みの主要特異方向とその直交補空間に配分し、勾配に基づいて更新を再スケーリングする。

## 著者の主張

- 著者らはAuroraを用いたWeatherBench 2の実験で、同じ低ランク予算の比較手法よりPROLAが低い誤差を示したと報告する。主実験では5.625度・6時間間隔の入力と1.5度・1時間間隔の目標を使用し、3時間先と6時間先を比較する。2012～2016年を学習、2017年を検証、2018年をテストに使用した。地域気象タスクについても追加評価を報告している。

## 裏取り・注意点

- unverified。手法と評価条件は論文本文で確認した。性能値は著者による実験報告であり、独立した実測や実用環境での再現性は未確認。結果の適用範囲は使用したデータ、バックボーン、予測時間、比較条件に依存する。投稿にあるコード配布条件は本記事の性能根拠として扱っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yoon, Bae, Lee, Kimによる原論文。書誌情報と公開日 https://arxiv.org/abs/2611.11318 。手法・実験・制約 https://arxiv.org/html/2611.11318 。

## 変更履歴

- 2026-12-25: 初回登録
