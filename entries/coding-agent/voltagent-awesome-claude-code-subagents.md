---
name: "Awesome Claude Code Subagents"
genre: "coding-agent"
url: "https://github.com/VoltAgent/awesome-claude-code-subagents"
repo: "VoltAgent/awesome-claude-code-subagents"
stars: 26722
forks: 3039
open_issues: 8
size_kb: 937
language: "Shell"
created: "2025-07-30"
updated: "2026-11-02"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 31
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:35:47.016008+00:00"
---

# Awesome Claude Code Subagents

> 出典の確認日時: 2026-11-22 13:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、Claude Code向けのサブエージェントをカテゴリ別にまとめたコレクションと説明している。プラグインとして導入する方法、手動で配置する方法、対話型インストーラー、Claude Codeを使ったインストール方法を案内している。

## 目的・背景

- 特定の開発タスク向けに専門化したClaude Codeサブエージェントを探して導入するためのコレクション。READMEは161以上のサブエージェントを10カテゴリに収録すると述べている。

## 依存関係

- プラグイン導入にはClaude Codeを使用する。README記載のスタンドアロンインストーラーにはcurlが必要。

## 実行条件

- README記載の手順では、プラグイン導入はClaude CodeのCLIを使用する。手動導入ではリポジトリを取得し、選んだエージェントファイルを `~/.claude/agents/` またはプロジェクト内の `.claude/agents/` にコピーする。対話型インストーラーはリポジトリ内の `install-agents.sh` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのプラグインマーケットプレイスに `VoltAgent/awesome-claude-code-subagents` を追加し、利用したいカテゴリのプラグインを `claude plugin install <plugin-name>` でインストールする。READMEの例は `voltagent-lang` と `voltagent-infra`。

## 変更履歴

- 2026-12-05: 初回登録
