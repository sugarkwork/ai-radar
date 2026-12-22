---
name: "Harness²: Recursive Agent Harnessing for an Open World"
genre: "article"
url: "https://arxiv.org/abs/2610.14224"
published: "2026-10-09"
flags: ["unverified"]
risk_notes: "性能値と手法の有効性は論文著者によるベンチマーク報告で、独立した再現確認はしていない。本文は実行条件に応じて動作や結果が異なり得るため、実用性・再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/leaf_sanren/status/2135021975043236262"]
fetched_at: "2026-12-21T16:19:52.303561+00:00"
---

# Harness²: Recursive Agent Harnessing for an Open World

## テーマ

- 固定した基盤モデルの周辺にある実行ハーネスを、タスクごとの実行証拠に基づいて改善し、その改善経験を将来のハーネス調整に活用する再帰的エージェント・ハーネシング手法。論文では編集対象を system prompt、guardrails、memory、skills、tool guidance、scripts、subagents、middleware plugin の8要素に分解する。

## 著者の主張

- 著者らは、Propose–Probe–Compose により、現行設定の参照実行を行い、共通条件で候補設定を試し、実行軌跡や成果物の行動上の差を根拠に変更を合成すると説明する。タスク終了後は改善記録を振り返り、実行比較で裏付けられた経験と採用ハーネスをライブラリに保存して後続タスクで再利用する。著者らの報告では、GLM-5とGemini 3.5 Flashを対象に、WorkBuddy-Benchで最大11.5点、JobBenchで最大4.5点、LABの部分合格率で最大11.8ポイントの向上があった。これらは論文内の著者報告であり、正解や成果物の正しさを保証するものではない。

## 裏取り・注意点

- 論文本文に上記の手順、実験結果、制約が記載されている。著者ら自身も、行動比較はタスクの正しさを検証するものではなく、実行の確率性やモデルの共有バイアスにより証拠の信頼性に限界があると述べる。本記事は論文内容の紹介であり、手法の独立再現や実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Harness²: Recursive Agent Harnessing for an Open World（arXiv:2610.14224v1）。論文本文と公開日を確認。

## 変更履歴

- 2026-12-22: 初回登録
