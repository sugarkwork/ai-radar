---
name: "MCP server for Obsidian"
genre: "mcp-server"
url: "https://github.com/MarkusPfundstein/mcp-obsidian"
repo: "MarkusPfundstein/mcp-obsidian"
license: "MIT"
stars: 4592
language: "Python"
created: "2024-11-29"
updated: "2026-08-31"
forks: 508
open_issues: 102
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 94
archived: false
flags: ["unverified"]
risk_notes: "READMEにはClaude Desktopの設定例があるが、Claude Code、Codex、ChatGPT Desktopとの互換性は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ugurunsoz/status/2130814756080488941"]
fetched_at: "2026-12-28T08:34:26.478768+00:00"
---

# MCP server for Obsidian

## 出来ること

- MCP経由でObsidian Vaultのファイル・ディレクトリ一覧、ノート内容の取得、テキスト検索、見出し・ブロック参照・frontmatterを基準にした既存ノートの編集、新規または既存ファイルへの追記、ファイルやディレクトリの削除ができるとREADMEに記載されています。

## 目的・背景

- ObsidianをMCPクライアントから操作し、Vault内のノートを検索・参照・更新するためのサーバーです。

## 依存関係

- ObsidianでLocal REST APIコミュニティプラグインを起動する必要があります。READMEはPython 3.11以上とmcp Python SDK 1.x（>=1.1.0,<2.0.0）を指定し、mcp 2.0では必要なServer APIが削除されたため起動時にエラーになると説明しています。

## 実行条件

- Obsidian REST APIのAPIキー、ホスト、ポートを環境変数OBSIDIAN_API_KEY、OBSIDIAN_HOST、OBSIDIAN_PORTで設定します。READMEに記載された既定値はホスト127.0.0.1、ポート27124です。uvxで起動する設定例とDockerでの起動例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ObsidianにLocal REST APIコミュニティプラグインをインストールして有効化し、APIキーを取得します。MCPクライアントのサーバー設定にmcp-obsidianを追加し、APIキー・ホスト・ポートを設定してuvx mcp-obsidianで起動します。

## 変更履歴

- 2026-12-28: 初回登録
