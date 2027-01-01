---
name: "FuExoMLP: Lightweight state-conditioned mapping of future covariates for time series forecasting"
genre: "article"
url: "https://arxiv.org/abs/2612.49998"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "性能値は論文著者による実験報告であり、独立実測ではない。コードは採択後に公開予定と記載されているため、現時点で公開コードの有無や再現性は確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138968683451924927"]
fetched_at: "2027-01-01T13:35:08.751158+00:00"
---

# FuExoMLP: Lightweight state-conditioned mapping of future covariates for time series forecasting

## テーマ

- 時系列予測で使う未来共変量を、予測ホライズンごとに処理するFuExoMLPの設計を扱う論文。

## 著者の主張

- 著者らは、過去系列の投影と未来共変量の写像を分離し、共変量をホライズンごとに共有MLPで処理する構成を提案している。最近の目的変数状態を要約して条件付けることで、状態と外生変数の非加法的な相互作用を表現すると説明。論文の要旨では、12データセットの比較で平均順位が最良、ホライズン局所写像が一致条件の全窓写像より24タスク中22タスクで優位、地域別前日負荷予測でDAG比MSEを21.7%削減し学習ステップ時間を約7分の1にしたと報告している。これらは著者らの実験報告。

## 裏取り・注意点

- arXiv掲載の要旨・書誌情報を確認。著者らはコードを採択後に公開予定としている。独立した再現実験や公開コードは確認していないため、報告された性能の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.49998

## 変更履歴

- 2027-01-01: 初回登録
