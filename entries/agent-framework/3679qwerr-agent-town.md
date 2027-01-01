---
name: "Agent Town"
genre: "agent-framework"
url: "https://github.com/3679qwerr/agent-town"
repo: "3679qwerr/agent-town"
license: "MIT"
stars: 42
language: "JavaScript"
created: "2026-11-15"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 58210
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126194315005198443"]
fetched_at: "2027-01-01T02:22:45.815839+00:00"
---

# Agent Town

## 出来ること

- 本機で動作し、Codex・Claude Codeなどのタスク、会話、実行状態を3Dの街として表示する。街区はAgent、車間はプロジェクト、包みはツール呼び出しに対応する。状態の確認、プロジェクト会話の閲覧、エラー記録への移動、実行摘要やイベント時系列の確認ができる。ログは自動検出され、APIキーは不要とREADMEに記載。

## 目的・背景

- 複数のAIコーディングタスクで現在の状態や注意が必要なセッションを見つけ、プロジェクトの履歴や実行状況へ移動できるローカル可視化ワークスペースとして説明されている。

## 依存関係

- Node.js 20以上。サーバーはNode.js HTTPとSSE、フロントエンドは原生JavaScriptとThree.js。通常実行にBlender、データベース、LLM APIは不要。

## 実行条件

- README記載の対象はローカル実行。初回起動にはNode.js 20以上が必要。CodexとClaude Codeのログはそれぞれ `~/.codex/sessions/**/*.jsonl` と `~/.claude/projects/**/*.jsonl` から検出し、Windowsでは `~` は `%USERPROFILE%` に対応する。天気情報の取得はネット接続を使う。派单機能は対応CLIのインストールが必要で、CLIのネットワーク動作はその設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/3679qwerr/agent-town.git`、`cd agent-town`、`npm install`、`npm start` の順に実行し、README記載のローカルアドレスを開く。Windows PowerShellで `npm.ps1` の実行が拒否された場合は `npm.cmd install` と `npm.cmd start` を使う。

## 変更履歴

- 2027-01-01: 初回登録
