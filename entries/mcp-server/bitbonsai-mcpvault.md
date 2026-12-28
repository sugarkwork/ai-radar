---
name: "MCPVault"
genre: "mcp-server"
url: "https://github.com/bitbonsai/mcpvault"
repo: "bitbonsai/mcpvault"
license: "MIT"
stars: 1777
language: "TypeScript"
created: "2025-09-21"
updated: "2026-12-22"
forks: 140
open_issues: 10
commits_30d: 79
commit_cadence: "daily"
commits_90d: 100
size_kb: 6320
archived: false
flags: ["unverified"]
risk_notes: "Node.js 22.12.0以降とMCP対応クライアントが必要。README記載の機能・安全制約は作者の説明に基づき、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ugurunsoz/status/2130814756080488941"]
fetched_at: "2026-12-28T08:34:20.792745+00:00"
---

# MCPVault

## 出来ること

- ローカルのObsidian vaultをMCP対応クライアントに公開し、ノートやファイルの読み取り・作成・編集・移動・削除、部分読み取り、検索、タグやfrontmatterの操作、wiki link解決など18種のMCPツールを提供するとREADMEに記載。Claude Desktop、Claude Code、ChatGPT Desktop（Enterprise+）、OpenCode、Gemini CLI、OpenAI Codex、IntelliJ IDEA 2025.1+、Cursor、Windsurf、Ontheiaの設定例がある。

## 目的・背景

- MCP対応AIクライアントからObsidian vault内のノートを扱うためのローカルMCPサーバー。クライアントがローカルstdioプロセスとして起動し、vaultのパスを渡す構成で、Obsidian本体やプラグインは不要とREADMEに記載。

## 依存関係

- Node.js 22.12.0以降、ローカルのObsidian vault、MCP対応AIクライアントが前提。エンドユーザー向け実行例はnpxで公開npmパッケージを起動する方法。

## 実行条件

- Node.js 22.12.0以降で実行。vaultパスを引数に指定し、MCP対応クライアントの設定にローカルstdioサーバーとして登録する。パス省略時は現在の作業ディレクトリをvault rootとして使用するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.12.0以降を用意する。2. `npx @bitbonsai/mcpvault@latest /path/to/your/vault` で起動する。3. Claude CodeなどのMCP設定に`command: npx`、`args: ["@bitbonsai/mcpvault@latest", "/path/to/your/vault"]`を登録する。4. クライアントからvaultのノート一覧や既知ノートの読み取りを依頼して接続を確認する。

## 変更履歴

- 2026-12-28: 初回登録
