---
name: "Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors"
genre: "eval"
url: "https://arxiv.org/abs/2611.18890"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "著者らの報告では5つの開発者コホートで評価し、未使用構成の順位比較10件中9件が期待方向だった。品質基準の通過は妥当性の必要条件であって十分条件ではなく、タスクの不明確さなど人手確認が残る。結果は論文内の実験報告であり、独立検証ではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123959614874026316"]
fetched_at: "2026-12-26T07:48:26.321748+00:00"
---

# Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors

## テーマ

- 社内の本番コード変更を利用して、コーディングエージェント向けのベンチマークを作成・検証する「Benchmark Factory」の手法。

## 著者の主張

- 著者らは、LLMメタエージェントがマージ済みコード変更から候補タスクを選ぶクエリと評価設定を作り、相対性能が既知のモデル群で実行し、ラベル不要の品質基準に通るまでクエリ・プロンプト・設定を修正すると説明する。5つの開発者コホートで作成したベンチマークについて、未使用構成のモデル順位比較10件中9件が期待方向だったと報告している。

## 裏取り・注意点

- arXivの論文本文で手法と実験報告を確認。品質基準は妥当性の必要条件であり十分条件ではないと著者ら自身が明記している。報告された結果は論文内の評価で、独立した再現確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Shervin Shahidiほか, “Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors,” arXiv:2611.18890. https://arxiv.org/abs/2611.18890

## 変更履歴

- 2026-12-26: 初回登録
