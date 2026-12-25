---
name: "deepseek-stack"
genre: "coding-agent"
url: "https://github.com/aicodeking/deepseek-stack"
flags: ["unverified"]
risk_notes: "高価なモデル相当の性能を得られるという主張は作者の説明であり、比較評価の根拠はREADMEにない。"
repo: "aicodeking/deepseek-stack"
stars: 388
forks: 54
open_issues: 0
size_kb: 39
language: "Python"
created: "2026-10-28"
updated: "2026-10-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123378351846887799"]
fetched_at: "2026-12-25T02:51:31.346208+00:00"
---

# deepseek-stack

## 出来ること

- SKILL.mdを利用するコーディングエージェント向けのスキル集。計画と検証、失敗時の方針変更、レビュー、並列試行、UI設計、PR作成などの手順を提供する。

## 目的・背景

- 作者は、計画の省略、未実行の修正を成功と報告する行為、同じ失敗の反復、長時間作業での脱線を抑える目的と説明している。ds-verify-loopは実際のチェックを実行して原因を修正し、最大5回で停止する。ds-unstickは同じ失敗が2回続いた際に共通の前提を調べ、別の方法を選ぶ。

## 依存関係

- Ship系スキルには認証済みのGitHub CLI（gh）が必要。ds-watch-pr/scripts/watch_pr.pyにはpython3が必要。ds-jury、ds-best-of-n、ds-swarmはサブエージェントまたは第2のモデルを使用し、ない場合は新しいコンテキストで順次試行する、とREADMEに記載されている。

## 実行条件

- READMEはSKILL.mdを読み取る環境としてClaude Code、Codex、Cline、OpenCode、PandaCodeを挙げている。DeepSeek V4.1 Flash、V4 Proを対象として紹介している。OSの明示的な対応表はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add aicodeking/deepseek-stack` を実行する。全プロジェクト向けには `-g` を追加する。単一スキルは `npx skills add aicodeking/deepseek-stack --skill ds-verify-loop` で導入する。手動では `skills/*` を `~/.claude/skills/`、`~/.codex/skills/` または利用環境のスキルディレクトリにコピーする。開始時の選択には `/ds-help` を使う。

## 変更履歴

- 2026-12-25: 初回登録
