---
name: "T3 Code"
genre: "coding-agent"
url: "https://github.com/pingdotgg/t3code"
repo: "pingdotgg/t3code"
license: "MIT"
stars: 86803
language: "TypeScript"
created: "2026-02-08"
updated: "2026-12-02"
forks: 15137
open_issues: 4090
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1322285
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/naka_1717/status/2120455099046875325"]
fetched_at: "2026-12-02T11:15:17.022142+00:00"
---

# T3 Code

## 出来ること

- Claude Code、Codex、Cursor、OpenCodeなどのコーディングエージェントをまとめて操作する制御基盤です。デスクトップ・Web・iOS・Androidから同じスレッドを利用でき、別のエージェントへの切り替えやタスク引き継ぎ、スレッド単位のGit worktreeでの作業、差分確認、commit・push・PR作成に対応するとREADMEは説明しています。ローカルネットワーク、Tailscale、T3 Connect経由のリモート利用も案内されています。

## 目的・背景

- エージェントを使った開発のため、性能、リモート利用、オープンなソースを重視した開発環境を提供することが目的とREADMEに記載されています。既にログイン済みのエージェントを操作し、トークンを再販しないと作者は説明しています。

## 依存関係

- 利用には、対応エージェントのうち少なくとも1つをインストールし、サインインしておく必要があります。READMEではClaude CodeまたはCodex CLIを例に、インストールとログインを案内しています。

## 実行条件

- macOS、Windows、Linux向けデスクトップアプリ、またはCLIから起動できます。README記載のCLI手順はUnix系で `curl -fsSL https://t3.codes/install.sh | sh`、Windows PowerShellで `irm https://t3.codes/install.ps1 | iex`、一時利用では `npx t3@latest` です。インストールスクリプトの実行条件や各エージェントの詳細要件は、参照されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップアプリまたはCLIをインストールし、利用するエージェントをインストールしてログインします。CLIでは `npx t3@latest` で一時起動でき、READMEによれば `t3` コマンドでサーバーを起動してWebアプリを開きます。スマートフォンから使う場合はアプリを導入し、リモートアクセス手順に従ってPCへ接続します。

## 変更履歴

- 2026-12-04: 初回登録
