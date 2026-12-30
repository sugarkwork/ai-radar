---
name: "What Does a Token Cost? A Mixture-of-Agents Measurement of Sufficient Per-Token Compute"
genre: "article"
url: "https://arxiv.org/abs/2610.02491"
published: "2026-10-01"
flags: ["unverified"]
risk_notes: "レイテンシ値は論文記載の投影値で、実運用での測定結果ではありません。評価条件や測定上の限界は論文本文を参照してください。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138335000567205986"]
fetched_at: "2026-12-30T21:08:07.535428+00:00"
---

# What Does a Token Cost? A Mixture-of-Agents Measurement of Sufficient Per-Token Compute

## テーマ

- Mixture-of-Agents（MoA）で、参照応答の各トークンを再現できる最小モデルの計算量を測り、トークン単位の計算配分を調べる研究。

## 著者の主張

- 著者らは、15モデルからなる3系列のパネルで参照系列を先行する正解トークン付きで逐次再現させ、最小の成功モデルの推論コストをそのトークンの「十分計算量」と定義する。要旨では、0.5Bモデルが主要ベンチマークの参照トークンの92〜95%を再現し、推定FLOPsのうち高コスト上位10%が64〜80%を占めたと報告。MATH-500全500問でのルーティングやドラフティングのレイテンシは投影値として提示されている。

## 裏取り・注意点

- 論文の手法と数値は著者らの報告として記載。論文要旨は十分計算量が必要量の上限になると説明しており、測定したモデルパネルや参照応答に依存する指標として読む必要がある。レイテンシ値は要旨でも projected latency とされ、実運用の実測値とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。提出日は2026-10-01、ページには2026-12-25改訂版（v2）も表示。

## 変更履歴

- 2026-12-30: 初回登録
