---
name: "BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization"
genre: "agent-framework"
url: "https://microsoft.github.io/DKI_LLM/boxbox/"
published: "2026-11-06"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2136324054667886997"]
fetched_at: "2026-12-25T18:19:46.240644+00:00"
---

# BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization

## テーマ

- 長時間のソフトウェア性能最適化タスクで、エージェントが実行中の経験をもとに、自身の実行ハーネスを再帰的に改訂する BOXBOX と、100タスクからなる PerfRace ベンチマークを紹介する研究記事。

## 著者の主張

- 記事によると、エージェントが `boxbox()` を呼ぶとカーネルがタスクを一時停止し、軌跡・ターミナルセッション・ワークスペースを保持してレビューを開始します。レビューではプロンプト、ツール、実行ロジック、コンテキスト管理を含むハーネスを改訂でき、カーネルが候補を検証して成功時に有効化し、検証または有効化に失敗した場合は従来版を保持または復元します。著者らは、同一の4時間予算でPerfRaceの評価を行い、BOXBOXのSpeedup@4hを1.702倍、最強ベースラインのHarness Scalingを1.539倍と報告しています。

## 裏取り・注意点

- 手順と数値は著者らのプロジェクト記事および論文要約に記載された研究内容です。記事の記述自体を技術手順の出典として扱っています。独立した再現や実機での動作確認は未確認であり、評価結果は著者らのPerfRace実験条件における報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- プロジェクト記事: https://microsoft.github.io/DKI_LLM/boxbox/
論文の書誌情報・初回投稿日: https://arxiv.org/abs/2611.09218

## 変更履歴

- 2026-12-25: 初回登録
