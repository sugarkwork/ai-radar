---
name: "Serein"
genre: "coding-agent"
url: "https://github.com/codejunkie99/Serein-Bot"
repo: "codejunkie99/Serein-Bot"
license: "MIT"
stars: 66
language: "Swift"
created: "2026-11-23"
updated: "2026-12-07"
forks: 7
open_issues: 3
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 37004
archived: false
flags: ["unverified"]
risk_notes: "対応するAIアプリやモデルの実利用条件・料金は各提供元に依存します。READMEでは、タスクとコンテキストが選択したエージェントアプリを通じて提供元へ送られ、提供元の料金が適用されると説明されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Av1dlive/status/2125282423772688737"]
fetched_at: "2026-12-28T06:08:45.337891+00:00"
---

# Serein

## 出来ること

- macOS向けの個人用アシスタント。Claude Code、Codex、Cursor Agent、OpenCode、Gemini CLI、Grok、Pi、Oh My Pi、およびOllama・LM Studio経由のローカルモデルを利用できるとREADMEに記載されています。最大3タスクを並行実行でき、各ターンのスナップショットを使ったUndo、権限設定、プラグインにも対応するとしています。

## 目的・背景

- READMEは「オープンソースのGrok Bot代替」と説明し、既に利用しているAIアプリをそれぞれのアカウントで動かすMac用アシスタントとして紹介しています。Sereinアカウントは不要と記載されています。

## 依存関係

- ソースからビルドする場合、macOS 14以降、Xcode command-line tools、Swift、Python 3が必要とREADMEに記載されています。利用するAIアプリやローカルモデルの追加要件はここでは確認できません。

## 実行条件

- macOS 14以降。Apple SiliconとIntelに対応するとREADMEに記載されています。配布ビルドは署名・公証済みとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布ビルドはREADME記載のserein.proから入手し、起動後にAIアプリを選んでサインインするか「Set up later」を選択します。ソースビルドはリポジトリをcloneし、`bash scripts/build.sh`、`python3 scripts/verify_package.py`を実行します。

## 変更履歴

- 2026-12-28: 初回登録
