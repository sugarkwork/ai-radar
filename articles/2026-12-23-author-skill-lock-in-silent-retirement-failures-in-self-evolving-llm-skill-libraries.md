---
name: "Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries"
genre: "article"
url: "https://arxiv.org/abs/2612.38463"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "記載された数値は論文の実験条件下での著者報告であり、独立した再現・実用環境での有効性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136145574076223748"]
fetched_at: "2026-12-24T18:02:14.578703+00:00"
---

# Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries

## テーマ

- 自己進化型LLMエージェントのスキルライブラリで、評価を続けても有害な助言が残る「skill lock-in」を扱う。著者らは、スキルの利用頻度の低さ、楽観的な評価フィードバック、ルーティング変更が絡む問題として分析している。

## 著者の主張

- 著者らは、PAWL（Paired Anytime-valid Watchdog for Libraries）を提案する。スキルがルーティングされたタスクでスキルをランダムに使わない試行も設け、タスクごとの「スキルなし」基準と比較し、繰り返し確認に有効な信頼区間を用いてスキルの削除・採用を管理するという。論文概要では、特定の楽観的フィードバック条件で、埋め込んだ有害スキル18件中16件をPAWLが退役させ、成功数ベースラインでは2件だったと報告している。

## 裏取り・注意点

- arXivの論文掲載ページで確認できた概要と提出日を記載。実験数値や手法の効果は著者による報告であり、ここでは独立再現や実用環境での有効性を確認していない。結果は論文に記載された条件・予算の範囲として読む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ: https://arxiv.org/abs/2612.38463

## 変更履歴

- 2026-12-24: 初回登録
