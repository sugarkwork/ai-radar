---
name: "agents configs"
genre: "coding-agent"
url: "https://github.com/adrian-2414745/agents"
repo: "adrian-2414745/agents"
license: "unknown"
stars: 0
language: "Shell"
created: "2026-09-09"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 18
size_kb: 82
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/userdris/status/2132615528346730666"]
fetched_at: "2026-12-26T12:43:34.186411+00:00"
---

# agents configs

## 出来ること

- agents、skills、CLAUDE.md、statusline-command.shをClaude Code設定先へシンボリックリンクで配置し、リポジトリのgit pull後に内容を更新できます。settings.json全体はリンクせず、statusLineキーをリンク済みスクリプトの実行に設定します。statusLineの設定にはjqが必要です。

## 目的・背景

- Claude Code設定をリポジトリ管理し、リンク経由で更新を反映する構成です。

## 依存関係

- statusLineキー設定にはjqが必要です。

## 実行条件

- READMEにはClaude Code設定先として~/.claudeまたはCLAUDE_CONFIG_DIRが記載されています。セットアップ後、スクリプト実行やuser_CLAUDE.mdまたはagentの変更後はClaude Codeの再起動が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、./setup_claude.shを実行します。-nまたは--dry-runで事前確認できます。既存ファイルは~/.claude/setup_claude-backups/<timestamp>/へ移動されます。新しいskillやagent、名前変更・削除を反映する場合は再度スクリプトを実行します。

## 変更履歴

- 2026-12-26: 初回登録
