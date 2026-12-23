---
name: "CGP: Physics Inspired Spatiotemporal Graph Forecasting of Monthly NO₂ across European Monitoring Stations"
genre: "article"
url: "https://arxiv.org/abs/2612.34496"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135710612504105072"]
fetched_at: "2026-12-23T12:15:41.611844+00:00"
---

# CGP: Physics Inspired Spatiotemporal Graph Forecasting of Monthly NO₂ across European Monitoring Stations

## テーマ

- 欧州25観測局の月次NO₂濃度を、過去12か月の観測から1・3・6か月先まで予測するCGP。事前学習済みChronos-Bolt-Tiny、Graph Attention Network、物理を参考にした季節・グラフ拡散の基準予測を組み合わせる。

## 著者の主張

- 著者らは時間特徴と観測局間の空間特徴を交差注意で統合し、基準予測に学習した残差補正を加える。8モデルとの比較で各予測期間のMAEが最小となり、順に1.7406、1.7540、1.9189 μg/m³だったと報告する。3か月予測では残差補正を除くとMAEが53.3%、物理を参考にした損失を除くと0.5%増加したという。

## 裏取り・注意点

- 数値は論文著者の実験報告。独立再現結果は確認していない。グラフ拡散項は平滑化の事前条件として用いられ、検証済みの大気輸送方程式ではないと本文に明記されている。実運用上の効果や他地域への汎化は本資料だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文、Mahima Kumavat、Khushwant Pilaniwala、Aditya Maheshwari。初回投稿2026-12-21、v2改訂2026-12-22。本文とコード・データへのリンクは https://arxiv.org/abs/2612.34496 から参照可能。

## 変更履歴

- 2026-12-23: 初回登録
