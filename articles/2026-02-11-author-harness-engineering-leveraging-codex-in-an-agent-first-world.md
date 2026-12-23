---
name: "Harness engineering: leveraging Codex in an agent-first world"
genre: "article"
url: "https://openai.com/index/harness-engineering/"
published: "2026-02-11"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133906374501294420"]
fetched_at: "2026-12-23T12:24:32.920807+00:00"
---

# Harness engineering: leveraging Codex in an agent-first world

## テーマ

- Codexを使う開発環境の設計。AGENTS.mdを入口として設計資料へ誘導し、テスト・レビュー・実行環境を整備する手順を紹介。複雑な作業は実行計画と進捗・意思決定の記録をリポジトリで管理する。

## 著者の主張

- Ryan Lopopoloは、Codexに変更の自己レビューと追加レビューを依頼し、指摘への対応と再確認を繰り返したと報告。作業ごとのGit worktreeでアプリを起動可能にし、Chrome DevToolsやログ・メトリクスをエージェントから参照できるようにしたという。構造上の制約は独自リンターと構造テストで検査し、定期的なタスクで文書の陳腐化や設計の逸脱を修正したと説明している。

## 裏取り・注意点

- unverified。実用性・再現性は独立検証していない。記事中の成果はOpenAIチームの報告。著者は自律動作が対象リポジトリの構造とツール整備に強く依存し、他の環境への一般化は未確認と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI、Ryan Lopopolo、2026-02-11。https://openai.com/index/harness-engineering/

## 変更履歴

- 2026-12-23: 初回登録
