---
name: "CCPM – The Project Manager Agent"
genre: "coding-agent"
url: "https://github.com/automazeio/ccpm"
repo: "automazeio/ccpm"
license: "MIT"
stars: 8462
language: "Shell"
created: "2025-08-18"
updated: "2026-11-04"
forks: 839
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1695
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:37:34.193562+00:00"
---

# CCPM – The Project Manager Agent

> 出典の確認日時: 2026-11-22 13:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- PRDの作成、エピックの計画、タスク分解、GitHub Issuesへの同期、複数エージェントによる並列実行を支援する。READMEではAgent Skills互換のハーネスで利用できると説明している。

## 目的・背景

- READMEは、セッション間での文脈喪失、並列作業の競合、要件のずれ、進捗の見えにくさを課題として挙げ、仕様からIssue・コード・コミットまで追跡できるワークフローを掲げている。効果に関する記述はREADME上の説明であり、独立した実測ではない。

## 依存関係

- README記載の前提はgit、認証済みのgh CLI、および作業対象のGitHubリポジトリ。

## 実行条件

- Agent Skills互換ハーネスでskill/ccpm/を指定する。READMEはClaude Code、Codex、OpenCode、Factory、Amp、Cursorなどを例示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、利用するハーネスからskill/ccpm/を参照する。Claude Codeではプロジェクト内の.claude/skills/ccpmへsymlinkまたはコピーする手順がREADMEにある。GitHub連携の前提としてgh CLIの認証と作業対象リポジトリが必要。

## 変更履歴

- 2026-12-05: 初回登録
