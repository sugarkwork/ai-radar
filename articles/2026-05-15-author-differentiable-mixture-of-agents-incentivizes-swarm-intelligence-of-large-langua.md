---
name: "Differentiable Mixture-of-Agents Incentivizes Swarm Intelligence of Large Language Models"
genre: "article"
url: "https://arxiv.org/abs/2605.15706"
published: "2026-05-15"
flags: ["unverified"]
risk_notes: "性能・効率・頑健性に関する記述は論文著者の実験報告。独立した再現・実用環境での有効性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136148358959894814"]
fetched_at: "2026-12-24T18:48:05.011002+00:00"
---

# Differentiable Mixture-of-Agents Incentivizes Swarm Intelligence of Large Language Models

## テーマ

- 大規模言語モデルのマルチエージェントシステムで、固定の通信構造や実行段数に頼らず、推論の各段階で利用するエージェントを選ぶDifferentiable Mixture-of-Agents（DMoA）を提案する研究論文。

## 著者の主張

- 論文の説明によると、DMoAは文脈と過去のルーティング情報を使う微分可能なルーターでエージェントを選択し、予測エントロピーを自己教師信号として最適化する。推論時には各段階で選択されたエージェントだけを動かす。著者らは9ベンチマークで評価し、性能、効率、頑健性、アンサンブル能力を報告している。これらは論文著者による報告である。

## 裏取り・注意点

- arXivの論文本文にはルーティング機構、最適化、推論手順と評価設定の説明がある。掲載する手法の一次資料として参照できる。独立実装や実用環境での再現性・効果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文：https://arxiv.org/abs/2605.15706

## 変更履歴

- 2026-12-24: 初回登録
