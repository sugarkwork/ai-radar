---
name: "DAGL: Direction-Aware Global-Local Modeling for Atmospheric Temporal Super-Resolution"
genre: "article"
url: "https://arxiv.org/abs/2612.36570"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立に確認していない。精度改善は著者の ERA5 実験に基づく報告。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/arnaudmercier/status/2135710289244868859"]
fetched_at: "2026-12-23T12:16:13.204454+00:00"
---

# DAGL: Direction-Aware Global-Local Modeling for Atmospheric Temporal Super-Resolution

## テーマ

- 6時間間隔の二つの大気場から中間時刻の大気場を復元する DAGL を提案。全球のスペクトル混合で広域の変化を表現し、中心と近傍の状態および相対方向に応じて局所情報を集約する。得られた方向重みを全球表現と局所表現の差の補正にも利用する。

## 著者の主張

- 著者は ERA5 の6時間端点制約付き復元実験で、ModAFNO と比較して正規化した変数平均の緯度重み付き RMSE を10.5%削減したと報告している。

## 裏取り・注意点

- arXiv の本文でモデルの入力・出力、学習損失、方向重みを使う補正の説明を確認した。改善率は著者の報告であり、独立実測ではない。端点の両方を入力する復元課題なので、未来の端点を利用できない予報への性能はこの結果から判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv 論文ページ](https://arxiv.org/abs/2612.36570)・[v1 本文](https://arxiv.org/html/2612.36570v1)

## 変更履歴

- 2026-12-23: 初回登録
