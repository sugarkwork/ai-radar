---
name: "GitHub MCP Server"
genre: "mcp-server"
url: "https://github.com/github/github-mcp-server"
repo: "github/github-mcp-server"
license: "MIT"
stars: 35286
language: "Go"
created: "2025-03-04"
updated: "2026-12-14"
forks: 5556
open_issues: 532
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 58591
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/zodchiii/status/2132162330683453734"]
fetched_at: "2026-12-15T06:44:35.879122+00:00"
---

# GitHub MCP Server

## 出来ること

- READMEによると、AIツールからGitHubに接続し、リポジトリやコードの参照、issue・pull requestの管理、コード分析、GitHub Actionsの実行状況や失敗の調査などを行えます。これらはREADMEに記載された機能説明であり、独立した実機検証ではありません。

## 目的・背景

- AIエージェント、アシスタント、チャットボットがGitHubの情報や機能を自然言語で扱えるようにするサーバーとして説明されています。

## 依存関係

- リモート版は、リモートMCPサーバーに対応するMCPホストが必要です。ローカル版もREADMEで案内されていますが、この抜粋にはその具体的な依存関係がありません。

## 実行条件

- READMEは、リモート版の前提として対応MCPホストと、適用されるポリシーの有効化を挙げています。VS Codeでのリモート接続とOAuthにはVS Code 1.101以降が必要と記載されています。OAuthではホスト側にGitHub AppまたはOAuth Appの設定が必要で、ホストによって対応状況や設定が異なります。GitHub Enterprise Serverはリモートサーバーのホスティングに対応しないと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のVS Code向けリモート設定例では、ホスト設定の`servers`に`github`を追加し、`type`を`http`、`url`を`https://api.githubcopilot.com/mcp/`に設定します。READMEにはワンクリック導入手順もあり、完了後にCopilot ChatのAgent modeを有効にするとサーバーが起動すると説明されています。PAT認証や他のMCPホストでは個別の設定が必要です。

## 変更履歴

- 2026-12-15: 初回登録
