---
name: "Claude Squad"
genre: "coding-agent"
url: "https://github.com/smtg-ai/claude-squad"
repo: "smtg-ai/claude-squad"
license: "AGPL-3.0"
stars: 8847
language: "Go"
created: "2025-03-09"
updated: "2026-11-13"
forks: 639
open_issues: 54
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 3440
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:35:40.079860+00:00"
---

# Claude Squad

> 出典の確認日時: 2026-11-22 13:34 UTC ～ 2026-11-22 13:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code、Codex、Gemini、Aiderなどのローカルエージェントを、ターミナル上で個別の作業領域に分けて並行管理する。各タスクはgit worktreeで分離され、セッションの作成・切替・再開、変更の確認、変更のコミットとpushを行える。

## 目的・背景

- 複数のエージェントに別々のタスクを進めさせ、1つのターミナル画面から管理するためのアプリ。READMEでは、変更を適用する前にレビューできること、各タスクの作業領域を分けて競合を避けることを特徴として挙げている。

## 依存関係

- READMEに記載された前提条件はtmuxとgh（GitHub CLI）。デフォルトの起動プログラムはclaudeで、Codex、Gemini、Aiderなども起動プログラムとして指定できる。

## 実行条件

- インストール後、ターミナルでcsを実行する。Codexを使う例ではOPENAI_API_KEYを設定してcs -p "codex"を実行する。全インスタンスのプロンプトを自動承認する-y/--autoyesオプションは実験的機能と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewの場合はbrew install claude-squadを実行し、README記載のシンボリックリンクを作成する。手動インストールはREADME記載のinstall.shコマンドで行い、その後csを起動する。Codexを使う場合はOPENAI_API_KEYを設定してcs -p "codex"を実行する。

## 変更履歴

- 2026-12-05: 初回登録
