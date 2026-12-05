---
name: "opcode"
genre: "coding-agent"
url: "https://github.com/winfunc/opcode"
repo: "winfunc/opcode"
license: "AGPL-3.0"
stars: 22456
language: "TypeScript"
created: "2025-06-19"
updated: "2026-11-06"
forks: 1704
open_issues: 335
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 19
size_kb: 3349
archived: false
flags: ["unverified"]
risk_notes: "READMEではリリース実行ファイルは今後公開予定とされているため、配布版の提供状況は確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:38:52.464536+00:00"
---

# opcode

> 出典の確認日時: 2026-11-22 13:38 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeのプロジェクトや過去セッションの閲覧・再開、カスタムエージェントの作成と別プロセスでの実行、利用状況の確認、MCPサーバー設定、セッションのチェックポイント作成・復元、CLAUDE.mdの編集を行うデスクトップGUIを提供する。これらはREADMEに記載された機能で、独立した動作検証ではない。

## 目的・背景

- READMEでは、Claude Codeのコマンドライン利用に視覚的な操作環境を加え、セッション管理やエージェント作成などを行うためのアプリとして説明されている。Anthropicとの提携・承認を受けたプロジェクトではないとも明記されている。

## 依存関係

- 利用にはClaude Code CLIが必要。ソースからビルドする場合はRust 1.70.0以降、Bun、Gitが必要で、OSごとの追加要件がある。LinuxではWebKitGTKなどのシステムライブラリ、macOSではXcode Command Line Tools、WindowsではMicrosoft C++ Build ToolsとWebView2が記載されている。

## 実行条件

- README記載のビルド対象OSはWindows 10/11、macOS 11以降、Ubuntu 20.04以降のLinux。最低4GB RAM、空きストレージ1GB以上。フロントエンド依存関係をbun installで導入し、開発実行はbun run tauri dev、製品ビルドはbun run tauri build。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code CLIとビルド要件を用意し、リポジトリを取得して `bun install` を実行する。開発実行は `bun run tauri dev`、ビルドは `bun run tauri build`。READMEではリリース実行ファイルは今後公開予定とされている。

## 変更履歴

- 2026-12-05: 初回登録
