---
name: "Second Brain"
genre: "coding-agent"
url: "https://github.com/bradautomates/second-brain"
repo: "bradautomates/second-brain"
license: "MIT"
stars: 236
language: "Python"
created: "2026-01-25"
updated: "2026-03-29"
forks: 56
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RealMarvelX/status/2119936676961136776"]
fetched_at: "2026-11-26T07:21:30.842905+00:00"
---

# Second Brain

> 出典の確認日時: 2026-11-26 07:20 UTC ～ 2026-11-26 07:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Claude Code上で自然言語の入力をタスク・プロジェクト・人物・アイデアに分類してObsidian vaultへ記録し、日次計画や日次レビューを生成する。Slackや会議記録をMCP経由で読むコンテキストファーマー、別ターミナルでClaude Codeに作業を委任する機能も説明されている。

## 目的・背景

- Gitで追跡するObsidian vaultを、Claude Codeで扱う個人用の知識・作業管理基盤として構成する。READMEは、変更をタイムスタンプ付きコミットとして記録し、外部コンテキストを定期的に取り込む設計を説明している。

## 依存関係

- README記載の前提はClaude ProまたはMax、Claude Code、Obsidian、Git。SlackやFirefliesの取り込みには対応するMCP接続が必要。READMEはmacOSにGitがプリインストールされていると記載している。

## 実行条件

- README記載の導入手順は、Claude Codeをインストール・認証し、テンプレートからPrivateリポジトリを作成してclone、Obsidianでvaultとして開いた後、`claude`を起動して`/start-second-brain`を実行する。READMEの手順はmacOSを前提としている。スケジュール実行にはクラウド、デスクトップ、またはセッション中のloopの各方式が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、テンプレートからPrivateリポジトリを作成してcloneし、Obsidianでフォルダをvaultとして開く。Claude Codeを起動して`/start-second-brain`を実行し、セットアップ後に`/new`、`/today`、`/history`などのコマンドを使う。

## 変更履歴

- 2026-12-05: 初回登録
