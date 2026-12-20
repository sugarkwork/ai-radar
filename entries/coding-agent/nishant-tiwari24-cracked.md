---
name: "cracked"
genre: "coding-agent"
url: "https://github.com/nishant-Tiwari24/cracked"
repo: "nishant-Tiwari24/cracked"
license: "MIT"
stars: 396
language: "TypeScript"
created: "2026-11-06"
updated: "2026-11-14"
forks: 64
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 84
size_kb: 475
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2120841656752590871"]
fetched_at: "2026-12-20T23:22:29.679923+00:00"
---

# cracked

## 出来ること

- READMEでは、Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI向けに、企業別の模擬DSA面接、隠しテストで採点するオンラインアセスメント、システム設計・HR面接、履歴書レビューとATSスコア、弱点に基づく準備計画を提供すると説明しています。これらはREADMEの機能説明であり、独立した実測結果ではありません。

## 目的・背景

- READMEによると、一般的な問題集だけでは実際の面接のやり取りや企業ごとの違いを練習しにくいことを解決する目的で作られています。対象として、大学最終学年・その前の学年の学生、新卒者、転職を目指すエンジニアを挙げています。

## 依存関係

- READMEの`/setup-cracked`の説明では、利用するスキルによってPython、SQLite、`gh`、テキスト読み上げツールを使う場合があるとしています。各スキルの具体的な依存条件はREADME本文だけでは特定できません。

## 実行条件

- READMEでは、Claude CodeとCodexはスキル間の引き継ぎをネイティブに行えると説明しています。それ以外のエージェントではスキル一式を導入し、`cracked-profile`を含めて、指定されたスキルの`SKILL.md`を開くよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するエージェントごとに、README記載のいずれか一つの方法で導入します。Claude Codeは`claude plugin marketplace add nishant-Tiwari24/cracked`、続けて`claude plugin install cracked@cracked`。Codexは`codex plugin marketplace add nishant-Tiwari24/cracked`、続けて`codex plugin add cracked@cracked`。その他のエージェントまたは編集可能なファイルを使う場合は`npx skills@latest add nishant-Tiwari24/cracked -a <agent>`を実行し、選択時に`setup-cracked`と`cracked-profile`を含めます。その後`/setup-cracked`を一度実行します。

## 変更履歴

- 2026-12-20: 初回登録
