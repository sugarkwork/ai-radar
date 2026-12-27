---
name: "AuditHub MCP Server"
genre: "mcp-server"
url: "https://github.com/Veridise/audithub-mcp"
repo: "Veridise/audithub-mcp"
license: "Apache-2.0"
stars: 22
language: "Python"
created: "2026-03-08"
updated: "2026-12-08"
forks: 0
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1105
archived: false
flags: ["unverified"]
risk_notes: "既定のツールは読み取り専用だが、タスク実行・バージョン作成・カスタム検出器編集は明示的な設定で有効化できる。AuditHubの利用条件や各機能の利用権限はREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/JarvissRadar/status/2131313242773360699"]
fetched_at: "2026-12-27T19:37:01.181491+00:00"
---

# AuditHub MCP Server

## 出来ること

- AuditHubの組織・プロジェクト情報の取得、ツールタスクの起動と監視、課題や検出結果へのアクセスをMCPツールとして提供する。READMEでは既定機能を読み取り専用・非破壊と説明している。タスク実行、プロジェクト版の作成、カスタム検出器の編集は設定で明示的に有効化できる。

## 目的・背景

- LLMベースのエージェントからAuditHubの機能にアクセスするためのMCPサーバー。READMEは、ツール出力を手動で確認するよう注意している。

## 依存関係

- Python 3.12以上とuvが前提。AuditHub MCPはMCP Python SDK v2 API（mcp>=2.3.0,<3）を使用する。PAQLはEmscripten WebAssemblyモジュールとして同梱され、Node.jsランタイムはPython依存関係として自動導入される。

## 実行条件

- PyPIでは未公開のため、README記載の方法ではGitHubリポジトリからuvでインストールするか、リポジトリをクローンしてuvで環境を同期する。エージェント側のMCP設定とaudithub-mcp用YAML設定が必要。設定ファイルには認証情報が含まれるため、READMEはファイル権限を400にするよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリから `uv tool install 'git+https://github.com/Veridise/audithub-mcp'` でインストールし、`audithub-mcp --help` で起動コマンドを確認する。その後、AuditHub MCPのYAML設定ファイルを用意し、利用するエージェントのMCPサーバー設定に `audithub-mcp --config <設定ファイルのパス>` を登録する。

## 変更履歴

- 2026-12-27: 初回登録
