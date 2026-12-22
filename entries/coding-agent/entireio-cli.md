---
name: "Entire CLI"
genre: "coding-agent"
url: "https://github.com/entireio/cli"
repo: "entireio/cli"
license: "MIT"
stars: 5429
language: "Go"
created: "2026-01-02"
updated: "2026-12-22"
forks: 518
open_issues: 471
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 790764
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135425574956830908"]
fetched_at: "2026-12-22T23:02:08.294626+00:00"
---

# Entire CLI

## 出来ること

- GitリポジトリでAIエージェントのセッションをチェックポイントとして記録し、コミットに関連付けます。READMEでは Claude Code、Codex、Cursor、Copilot CLI、OpenCode、Antigravity、Factory AI Droid、Pi などに対応すると説明しています。EntireのGitホスティングや、変更のレビュー用TrailもCLIから扱えます。

## 目的・背景

- READMEは、エージェントと人間が共同で作業するGit forgeを説明しています。エージェントセッションをコミットに結び付けて記録し、変更の確認やプロジェクトメモリーに利用する設計です。

## 依存関係

- Git 2.29以降が必要です。セッション記録には対応エージェントを選び、`entire enable`でそのエージェントのフックとEntireのGitフックを導入します。

## 実行条件

- README記載の対応OSはmacOS、Linux、Windowsです。WindowsはPowerShell 5.1以降のインストール手順があります。セッション記録はアカウントなしで利用できるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象のGitリポジトリに移動し、`entire enable`を実行して利用するエージェントを選びます。続けて`entire status`で現在のセッションとチェックポイントのアップロード先を確認します。

## 変更履歴

- 2026-12-22: 初回登録
