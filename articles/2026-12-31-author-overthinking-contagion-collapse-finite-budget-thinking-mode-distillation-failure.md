---
name: "Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery"
genre: "article"
url: "https://arxiv.org/abs/2612.49677"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "結果は著者らによる論文内の実験報告で、独立した再現・検証は確認していない。著者自身も3 seedの統計検定の検出力などに限界を記載している。結論は論文が扱うQwen3のモデル規模、学習設定、トークン予算等の実験条件に限定して読む必要がある。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/crazyMLguy/status/2139200804750053452"]
fetched_at: "2027-01-02T13:07:00.833316+00:00"
---

# Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery

## テーマ

- Qwen3の推論モードモデルを対象に、4B教師から小型モデルへのon-policy distillationが有限トークン予算下の数学性能や推論終了率に与える影響を調べ、ゼロ教師の長さ考慮型RL手法と比較した研究。

## 著者の主張

- 著者らは、Qwen3-4Bの推論をQwen3-0.6Bへ蒸留した複数条件で、MATH-500の@2048精度がベースモデルより18〜22ポイント低下し、2048トークン以内に推論を閉じられない割合が55.0%から77.2〜81.2%へ増えたと報告する。一方、ゼロ教師の長さ考慮型RLで切り詰めを減らし、Budget-GRPOが3 seed平均のMATH@2048を0.6Bで+15.8ポイント、1.7Bで+23.9ポイント改善したと主張する。これらは論文内の実験結果であり、独立実測ではない。

## 裏取り・注意点

- arXiv本文には実験プロトコル、デコード条件、評価セット、各手法の比較、統計検定と限界が記載されている。主な評価はQwen3の0.6B〜8B規模、1k〜4kトークン予算等の限定された設定で行われており、一般のモデルや学習条件へそのまま一般化できるとは確認できない。論文は著者らによるプレプリントで、独立した再現結果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ・公開日: https://arxiv.org/abs/2612.49677
論文本文: https://arxiv.org/html/2612.49677v1

## 変更履歴

- 2027-01-02: 初回登録
