---
name: "Taxonomy of multi-agent design patterns, anti-patterns, and lessons from manufacturing"
genre: "agent-framework"
url: "https://aws.amazon.com/blogs/machine-learning/taxonomy-of-multi-agent-design-patterns-anti-patterns-and-lessons-from-manufacturing/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "unverified。設計指針の実用性・再現性は未確認。効果やコストに関する記述は著者の説明であり、独立実測ではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:44:41.194862+00:00"
---

# Taxonomy of multi-agent design patterns, anti-patterns, and lessons from manufacturing

## テーマ

- マルチエージェントの設計を固定的な制御フローとモデルが決める制御フローに分け、製造業の例で選定方法を説明する。

## 著者の主張

- まず文章生成以外の操作が必要か、解法を事前に定義できるかを確認する。専門性の分離が有益なら順次処理・条件分岐・並列処理を検討し、探索中に副課題が判明する場合に計画型などを検討する。再試行上限、構造化された引き継ぎ、人間の承認を設計に組み込むことを推奨している。

## 裏取り・注意点

- 公式記事には選定用の決定木、パターン比較、アンチパターンと対策の説明がある。信頼性の数値例は各段階の成功率を95%とし、逐次処理で再試行なしと仮定した試算。実環境の性能保証には使えない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS Artificial Intelligence Blog。Malini Sethi、Deepesh Koppunuru、Kamlesh Mariwala、Sandy Hsieh、2026年11月16日公開。https://aws.amazon.com/blogs/machine-learning/taxonomy-of-multi-agent-design-patterns-anti-patterns-and-lessons-from-manufacturing/

## 変更履歴

- 2026-12-23: 初回登録
