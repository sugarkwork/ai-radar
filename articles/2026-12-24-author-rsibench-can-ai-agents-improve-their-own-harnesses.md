---
name: "RSIBench: Can AI Agents Improve Their Own Harnesses?"
genre: "article"
url: "https://arxiv.org/abs/2612.41450"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "結果は論文著者による報告で、独立した再現確認はしていません。記載された数値や手法の実用性・再現性は未確認です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136643157823537212"]
fetched_at: "2026-12-26T15:28:56.864297+00:00"
---

# RSIBench: Can AI Agents Improve Their Own Harnesses?

## テーマ

- モデルの重みを固定したまま、エージェントが自身のハーネスをタスク軌跡に基づいて改訂し、その改善が未見タスクにも一般化するかを調べるベンチマーク「RSIBench」の論文。

## 著者の主張

- 著者らは、Terminal、Environment Learning、Software Engineering、Scienceの4領域・100タスクで7モデルを評価したと報告。学習タスクで改善した改訂版ハーネスを次のラウンドに採用し、最終ハーネスを保留タスクで評価する。論文の要旨では、Claude Opus 5の保留タスク全体のRSI liftを+8.33ポイント、GPT-5.5を+0.55ポイントと報告し、GPT-5.5ではScienceの学習タスクでの改善に対して保留タスクで8.33ポイント低下した例も示している。これらは著者による実験結果の記述。

## 裏取り・注意点

- arXiv掲載の論文本文で、評価の枠組みと結果の要旨を確認。本文には実験設定や事例分析も掲載されている。論文ページはコードとデータの公開先としてプロジェクトページを案内しているが、ここでは配布物の内容や実行を確認していない。数値の独立検証・再現性・実運用での有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.41450
論文HTML本文: https://arxiv.org/html/2612.41450v1

## 変更履歴

- 2026-12-26: 初回登録
