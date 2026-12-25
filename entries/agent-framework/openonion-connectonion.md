---
name: "ConnectOnion"
genre: "agent-framework"
url: "https://github.com/openonion/connectonion"
repo: "openonion/connectonion"
stars: 1576
forks: 245
open_issues: 770
size_kb: 213933
language: "Python"
created: "2025-07-28"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133435154333126719"]
fetched_at: "2026-12-25T06:46:52.662390+00:00"
---

# ConnectOnion

## 出来ること

- READMEでは、CLIの `co` からGmail、Outlook、ログイン済みブラウザー、ファイル、チャットアプリなどをエージェントに接続できると説明している。`co rem` は作業のコンテキストをローカルに保持し、次のタスクへ引き継ぐ機能として紹介されている。

## 目的・背景

- Claude Code、Codex、CursorなどからCLIを利用する構成を提案している。作者はCLIのヘルプとコマンドを利用し、MCPサーバーの設定を省く設計と説明している。

## 依存関係

- READMEはPyPIの配布先とPython対応バージョンのバッジを掲載している。具体的な依存パッケージと各連携の認証要件は添付部分では確認できない。

## 実行条件

- CLI名は `co`。Gmail、Outlook、ブラウザーなどの連携先が列挙されている。OS別の対応条件や認証手順は添付部分に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGet startedからインストール手順を確認する。掲載コマンドには、初期化の `co init`、Gmail連携の `co gmail`、コンテキスト管理の `co rem` がある。各コマンドの詳細はREADMEからリンクされたCLI文書を参照する。

## 変更履歴

- 2026-12-25: 初回登録
