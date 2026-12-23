---
name: "Paradev"
genre: "coding-agent"
url: "https://github.com/ParadevAI/Paradev"
repo: "ParadevAI/Paradev"
license: "MIT"
stars: 17655
language: "TypeScript"
created: "2025-10-21"
updated: "2026-12-23"
forks: 1603
open_issues: 1459
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1356790
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindows版は未提供で、Linux版は実験的。worktreeはプロセスを隔離せず、マージ時には変更が競合する可能性がある。自動化とリモートアクセスにはProプランが必要。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2134025999289643196"]
fetched_at: "2026-12-23T08:12:18.021427+00:00"
---

# Paradev

## 出来ること

- Claude Code、CodexなどのCLIエージェントを並列に起動する。各タスクにGit worktree、ブランチ、ターミナルを割り当てる。差分レビュー、PR確認、ブラウザでのプレビューにも対応するとREADMEは説明している。

## 目的・背景

- 複数のコーディングエージェントの作業ファイルを分け、並行作業を管理するためのワークスペース。異なる実装案を試して比較できる。マージ時の競合やプロセスの隔離は別途考慮する必要がある。

## 依存関係

- 利用にはGitと既存のコーディングエージェントが少なくとも1つ必要。GitHub CLI（gh）は任意で、PR操作に使用する。

## 実行条件

- READMEにはmacOS用のApple Silicon・Intel向けdmgと、実験的なLinux x64 AppImageが掲載されている。Windows版は未提供。クラウドワークスペースは有料プランに含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEから対応OSのアプリを入手する。
2. ローカルのリポジトリを追加するか、リポジトリをクローンする。
3. ワークスペースを作成し、CLIエージェントを選んで小さな変更を依頼する。
4. Changesで差分を確認し、テストとプレビューを行ってからコミットする。

## 変更履歴

- 2026-12-23: 初回登録
