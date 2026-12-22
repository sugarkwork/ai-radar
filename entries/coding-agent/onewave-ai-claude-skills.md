---
name: "Claude Skills Library"
genre: "coding-agent"
url: "https://github.com/OneWave-AI/claude-skills"
repo: "OneWave-AI/claude-skills"
license: "MIT"
stars: 485
language: "Python"
created: "2025-10-22"
updated: "2026-12-04"
forks: 81
open_issues: 8
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 14
size_kb: 8475
archived: false
flags: ["unverified"]
risk_notes: "投稿のFable 5.2での利用、無料であること、レンダーを自動確認することは、添付READMEでは確認できません。READMEの導入先として挙がるのはClaude Code、Codex CLIなどで、Fableへの対応は記載されていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mikenevermiss/status/2122253049410302351"]
fetched_at: "2026-12-21T19:21:47.006423+00:00"
---

# Claude Skills Library

## 出来ること

- READMEでは、business、everyday life、codingの3分野にわたる230個のClaude Code向けskillを掲載しています。各skillは単一のSKILL.mdファイルで、READMEはAgent Skills標準に沿い、Claude Code、OpenAI Codex CLI、Gemini CLI、Cursorなどで同じファイルを利用できると説明しています。

## 目的・背景

- 単一ファイルで完結するskillをこのリポジトリに置き、manifestやbuild stepが必要なものは別のcompanion repoに置く方針がREADMEに記載されています。

## 依存関係

- READMEによると、各skillはself-containedで依存関係およびbuild stepは不要です。

## 実行条件

- READMEはClaude Code、OpenAI Codex CLI、Gemini CLI、Cursorなどで利用できると説明しています。各ツールのskills directoryをclone先に向ける方式です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで単一skillを入れる場合は `claude skill install OneWave-AI/claude-skills/<skill-name>`。ライブラリ全体を使う場合は `git clone https://github.com/OneWave-AI/claude-skills.git ~/.claude/skills`、Codex CLIの場合は `git clone https://github.com/OneWave-AI/claude-skills.git ~/.codex/skills` とREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
