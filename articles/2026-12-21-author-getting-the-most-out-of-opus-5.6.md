---
name: "Getting the most out of Opus 5.6"
genre: "prompt-design"
url: "https://claude.dev/blog/getting-the-most-out-of-opus-5-6/"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2135333283072549040"]
fetched_at: "2026-12-22T13:06:52.173855+00:00"
---

# Getting the most out of Opus 5.6

## テーマ

- Opus 5.6をClaude CodeやAPIで使う際の指示設計。課題全体と評価方法を渡し、必要な検証量を指定し、旧モデル向けの指示を見直す方法を紹介する。

## 著者の主張

- Addy Osmaniは、図面やスクリーンショットを直接渡し、期待する成果と確認方法を示すことを推奨する。小さな修正ではテストの終了条件を指定し、大きな成果物では具体的な追加レビューを依頼する。CLAUDE.mdの古い文章ルールを点検する例として、Claude Codeの `/doctor prompt-audit` を挙げている。比較実験ではチェス100戦中98勝、図面の数量確認31項目を5回とも正解と報告。回路基板の変更課題はOpus 5.6が最終レビュー後に5回中4回、5.5は0回合格したという。

## 裏取り・注意点

- unverified。手順の実用性・再現性は未確認。比較結果は記事著者側の報告であり、独立実測ではない。記事には同一プロンプトによる比較でも実行時間や追加入力が異なる例がある。棚卸し機能は公式の最適化文書でも説明されるが、そこでは `/claude-api prompt-audit` と案内されている。コマンド名は利用するスキルや環境に応じて確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [著者記事](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)／[Claude公式最適化文書](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)

## 変更履歴

- 2026-12-22: 初回登録
