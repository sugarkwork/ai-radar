---
name: "Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow"
genre: "article"
url: "https://arxiv.org/abs/2611.23751"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "費用とモデル呼び出し時間の削減率、タスク信頼性の維持は論文著者による3つの未見ベンチマークでの報告。独立再現や実運用での一般化は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/gauravsmanola/status/2123737556369932738"]
fetched_at: "2026-12-25T19:47:35.941120+00:00"
---

# Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow

## テーマ

- LLMエージェントが各判断で大規模モデルを呼び出すコストと遅延を減らすため、既存の手続き型スキルから判断箇所を抽出し、複数ワークフローで使う軽量なSystem-1モデルを構築するAnyS1を提案する研究論文。

## 著者の主張

- 著者らは、1,000件超の公開スキルから判断点を抽出し、4Bのpointer型System-1を学習したと説明する。実行時は信頼度が閾値を下回る場合にSystem-2へフォールバックする。著者らの評価では、未見の3ベンチマークでタスク信頼性を保ちつつ、未コンパイルのSystem-2エージェントに比べエピソード費用を75〜91%、モデル呼び出し時間を63〜92%削減し、閾値のゼロショット転移でも性能を維持したと報告している。これらは論文内の著者報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで確認できる内容は、論文の要旨と書誌情報に基づく。削減率や信頼性の主張は著者らのベンチマーク評価として扱う。独立再現や実運用での一般化は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.23751

## 変更履歴

- 2026-12-25: 初回登録
