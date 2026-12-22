---
name: "Model Compression with Exact Budget Constraints via Riemannian Manifolds"
genre: "article"
url: "https://arxiv.org/abs/2605.00649"
published: "2026-05-01"
flags: ["unverified"]
risk_notes: "unverified：論文記載の手順・実験結果について、実用上の有効性と第三者による再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122239010013655240"]
fetched_at: "2026-12-21T18:20:10.522693+00:00"
---

# Model Compression with Exact Budget Constraints via Riemannian Manifolds

## テーマ

- モデル圧縮などの離散選択を予算制約下で最適化する手法、Riemannian Constrained Optimization（RCO）を説明する論文。

## 著者の主張

- 著者らは、softmaxで表した選択 logits の期待コスト制約を多様体として扱い、接空間への勾配射影、Adam更新後の二分探索による予算面への復帰、Adamの一次モーメントの接空間への輸送を組み合わせる手順を提示している。離散割当はGumbel-STEと予算制約付き動的計画法で扱う。著者らは合成問題およびLLM圧縮実験で既存手法と同等以上の性能や短い実行時間を報告している。

## 裏取り・注意点

- 手順と性能の記述は論文本文・アルゴリズムに基づく。論文自身が、Gumbel-STEでは目的関数の改善や最終割当の品質は理論保証ではなく実験的に評価すると説明している。また、連続 logits 上の期待予算は各反復で厳密に保つ一方、離散化後はコスト格子への丸めにより小さなずれがあり得る。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（初回投稿日 2026-05-01、確認した版 v3）：https://arxiv.org/abs/2605.00649
本文・アルゴリズム：https://arxiv.org/html/2605.00649v3

## 変更履歴

- 2026-12-22: 初回登録
