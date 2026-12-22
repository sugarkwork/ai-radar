---
name: "Parallel Code"
genre: "coding-agent"
url: "https://github.com/johannesjo/parallel-code"
repo: "johannesjo/parallel-code"
license: "MIT"
stars: 1140
language: "TypeScript"
created: "2026-02-18"
updated: "2026-12-21"
forks: 156
open_issues: 54
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 80122
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135150572516888958"]
fetched_at: "2026-12-22T06:34:40.274853+00:00"
---

# Parallel Code

## 出来ること

- Claude Code、Codex、OpenCode、Copilot、AntigravityなどのCLIエージェントを同じボードで管理し、タスクごとにブランチとGit worktreeを作って作業を分離する。差分の確認、行単位のコメントをエージェントへ返す操作、変更のマージまたはプルリクエストへのプッシュに対応するとREADMEは説明している。エージェントはローカルPC上で動く。

## 目的・背景

- 複数のコーディングエージェントを並行して使い、各タスクの状態や変更を一つのボードで確認するためのデスクトップアプリ。READMEではMITライセンス、追加プラットフォーム料金なし、macOS・Linux対応と説明している。

## 依存関係

- ソースからビルドする場合はNode.js 22.12以降が必要。READMEの手順ではnpmを使う。

## 実行条件

- README記載の対応プラットフォームはmacOSとLinux。利用には少なくとも1つのエージェントCLI（Claude Code、Codex CLI、OpenCode、Copilot CLIまたはAntigravity CLI）のインストールが必要。エージェントは各CLIとして実行され、利用者自身のログインとプランを使う。WindowsではnpmスクリプトをGit Bash経由で実行するよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースページからmacOS用.dmg、Linux用.AppImageまたは.debを取得するか、Homebrewで `brew install --cask parallel-code` を実行する。対応するエージェントCLIを少なくとも1つ用意し、Parallel Codeを開いてコードのフォルダーを選んでタスクを開始する。ソースから試す場合は `git clone https://github.com/johannesjo/parallel-code.git`、`cd parallel-code`、`npm install`、`npm run dev` の順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
