---
name: "Desktop Commander MCP"
genre: "mcp-server"
url: "https://github.com/wonderwhy-er/DesktopCommanderMCP"
repo: "wonderwhy-er/DesktopCommanderMCP"
license: "MIT"
stars: 10686
language: "JavaScript"
created: "2024-12-04"
updated: "2026-12-21"
forks: 1296
open_issues: 415
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 77515
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2122924699751743682"]
fetched_at: "2026-12-23T14:47:34.835410+00:00"
---

# Desktop Commander MCP

## 出来ること

- 公式READMEによると、MCP経由でファイルの読み書き・検索・編集、ターミナルコマンドの実行とプロセス管理ができる。CSV/JSON/Excelの分析、Excel・PDF・DOCXの操作も機能として記載されている。ChatGPT、Claude webなどのリモートクライアントからRemote MCPで使う機能も案内されている。

## 目的・背景

- 開発ツールをチャットから利用できるようにするMCPサーバー。READMEではMCP Filesystem Serverを基盤とし、検索や置換などのファイル編集機能を追加すると説明している。

## 依存関係

- README記載のClaude Desktop向けnpx導入方法はNode.jsが必要。Docker導入方法はDocker Desktopを前提としている。導入方法とクライアントによって条件が異なる。

## 実行条件

- Claude Desktopでは、README記載のnpx setup、設定ファイルへのMCPサーバー登録、またはローカルclone後のnpm run setupなどで導入し、Claude Desktopを再起動する。ChatGPTやClaude webなどのリモートクライアント向けにはRemote device launchersの案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude DesktopでNode.jsを使う場合、ターミナルで `npx @wonderwhy-er/desktop-commander@latest setup` を実行し、Claudeが起動中なら再起動する。READMEには手動で `claude_desktop_config.json` にMCPサーバー設定を追加する方法も掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
