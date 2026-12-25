---
name: "Map-Distribution Mixture-of-Experts for Multi-Agent Pathfinding"
genre: "article"
url: "https://arxiv.org/abs/2610.25991"
published: "2026-10-19"
flags: ["unverified"]
risk_notes: "実用環境での効果や再現性は独立に確認していない。論文の要約では、MoEは事前学習済み方策等を上回る場合がある一方、同等パラメータの単一モデルには及ばない結果も報告されている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/arnaudmercier/status/2136580913240637889"]
fetched_at: "2026-12-25T23:45:18.457710+00:00"
---

# Map-Distribution Mixture-of-Experts for Multi-Agent Pathfinding

## テーマ

- Multi-Agent Pathfinding（MAPF）向けの学習ベース方策に、地図分布ごとの専門家モデルとルーターを組み合わせるMixture-of-Experts（MoE）方式を扱う研究論文。

## 著者の主張

- 著者らは、各エージェントの局所状況に応じて専門家の出力を選択的に融合するルーターを提案し、グラフニューラルネットワーク方策と再帰的なaction-token refinementモデルで評価したと説明している。要約では、教師あり学習と強化学習による専門家の微調整を組み合わせた実験で、事前学習済み方策や既存手法を上回る場合があった一方、適切に学習した同等パラメータの単一モデルはMoEを上回ったとも報告している。

## 裏取り・注意点

- 論文の要旨とarXiv掲載情報を確認。上記の性能結果は著者らの実験報告であり、独立した再現や実運用での有効性を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.25991

## 変更履歴

- 2026-12-25: 初回登録
