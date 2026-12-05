---
name: "CloudCLI (Claude Code UI)"
genre: "coding-agent"
url: "https://github.com/siteboon/claudecodeui"
repo: "siteboon/claudecodeui"
license: "AGPL-3.0"
stars: 14719
language: "TypeScript"
created: "2025-06-25"
updated: "2026-11-19"
forks: 2154
open_issues: 397
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 22277
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:38:23.847689+00:00"
---

# CloudCLI (Claude Code UI)

> 出典の確認日時: 2026-11-22 13:37 UTC ～ 2026-11-22 13:38 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code、Cursor CLI、Codexを操作するデスクトップ・モバイル対応UI。チャット、統合シェル、ファイル閲覧・編集、Git操作、ブラウザー利用、セッション管理、プラグインに対応するとREADMEに記載。

## 目的・背景

- CloudCLI Cloudを支えるオープンソースのUI層。自分のマシンでセルフホストする方法、Docker Sandboxで分離して実行する方法、管理環境のCloudCLI Cloudが案内されている。

## 依存関係

- セルフホストのnpm実行にはNode.js v22以降が必要。Claude CodeなどのAIサブスクリプションは利用者側で用意する。Docker Sandboxにはsbx CLIが必要。

## 実行条件

- READMEではセルフホスト版は無料・オープンソースと説明。npm版およびDocker Sandbox版はマシンを稼働させておく必要がある。Claude Codeのツールは既定で無効で、使用する場合は設定画面で個別に有効化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js v22以降を用意し、`npx @cloudcli-ai/cloudcli` を実行する。グローバルインストールの場合は `npm install -g @cloudcli-ai/cloudcli` の後に `cloudcli` を実行する。

## 変更履歴

- 2026-12-05: 初回登録
