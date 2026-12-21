---
name: "Personalized Federated Diffusion for Client-Specific Distribution Estimation"
genre: "article"
url: "https://arxiv.org/abs/2612.30119"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2134890692774166827"]
fetched_at: "2026-12-21T06:27:30.517329+00:00"
---

# Personalized Federated Diffusion for Client-Specific Distribution Estimation

## テーマ

- Shuyuan Wu、Jian Huang による個別化連合拡散の研究。クライアントの識別子を条件として使い、生データを各拠点に保持したまま分布を共同推定する。

## 著者の主張

- 各拠点のデータに識別子を付け、標本数で重み付けしたノイズ除去損失で共有ネットワークとローカル埋め込みを学習する。生成時は識別子を固定して逆拡散を行う。著者は一定の仮定下での誤差上界を示し、シミュレーションと心電図データで評価したと報告している。心電図では5拠点すべてで特徴空間の MMD² と sliced Wasserstein 距離が比較対象より低かったという。

## 裏取り・注意点

- unverified。手法と実験結果は論文の記述に基づく。実用性・再現性および報告された改善は独立に検証していない。理論上の改善は分布構造や正則性などの条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv の書誌情報 https://arxiv.org/abs/2612.30119 および v1 本文の第2節、第5～7節 https://arxiv.org/html/2612.30119v1

## 変更履歴

- 2026-12-21: 初回登録
