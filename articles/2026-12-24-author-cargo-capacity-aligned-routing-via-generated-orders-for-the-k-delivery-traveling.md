---
name: "CARGO: Capacity-Aligned Routing via Generated Orders for the k-Delivery Traveling Salesman Problem"
genre: "article"
url: "https://arxiv.org/abs/2612.40635"
published: "2026-12-24"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136369197294723195"]
fetched_at: "2026-12-25T08:05:24.327407+00:00"
---

# CARGO: Capacity-Aligned Routing via Generated Orders for the k-Delivery Traveling Salesman Problem

## テーマ

- シェア自転車の再配置などを想定した、車両容量を守りながら移動距離を短縮するニューラル組合せ最適化手法。

## 著者の主張

- Explore で容量制約を課さず訪問順の循環列を生成し、容量を考慮して順位付けする。Compile で必要に応じて順序を変更し、実行可能な経路に変換する。Refine で積載量と経路上の位置に応じた遷移統計を使い、追加探索を誘導する。著者は均衡した回収・配送イベント列からの実行可能経路生成を証明し、合成データと上海道路網由来のデータで比較評価したと報告している。

## 裏取り・注意点

- 本文で手法の構成、単位需要、単一車両、回収品に固定の配送先ペアがないという前提を確認した。著者は N≤50 で学習したモデルが N=100、200 に再学習なしで適用できたと報告している。N は回収数および配送数。性能は論文内の比較条件に基づく。unverified。実用性・再現性は独立に未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Jiajun He、arXiv:2612.40635v1。概要・投稿履歴 https://arxiv.org/abs/2612.40635 本文 https://arxiv.org/html/2612.40635v1

## 変更履歴

- 2026-12-25: 初回登録
