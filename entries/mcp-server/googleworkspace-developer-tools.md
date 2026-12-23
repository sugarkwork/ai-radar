---
name: "Google Workspace Developer Tools"
genre: "mcp-server"
url: "https://github.com/googleworkspace/developer-tools"
repo: "googleworkspace/developer-tools"
stars: 287
forks: 73
open_issues: 9
size_kb: 3987
language: "TypeScript"
created: "2025-06-20"
updated: "2026-06-01"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135644577541300367"]
fetched_at: "2026-12-23T10:50:31.912740+00:00"
---

# Google Workspace Developer Tools

## 出来ること

- READMEによると、VS CodeでGoogle WorkspaceのOAuth2スコープを検査し、警告や提案を表示する。公式APIレジストリとの照合、機密・制限付きスコープの強調表示、ホバーでの説明表示に対応するとされる。MCPサーバーの統合サポートも記載されている。

## 目的・背景

- Google Workspace APIや連携機能の開発を支援する拡張機能・ユーティリティのモノレポ。VS Code拡張とGemini CLI拡張の導入方法を提供する。

## 依存関係

- リポジトリの開発にはpnpmとTurboを使用する。Gemini CLI拡張の導入にはgeminiコマンドが必要。

## 実行条件

- 開発環境ではNode.js 18以降を推奨。VS Code拡張はVisual Studio MarketplaceまたはOpen VSXから導入できるとREADMEに記載されている。対応OSの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VS Codeで拡張機能を開き、Google Workspace Developer Toolsを検索してインストールする。CLIでは `code --install-extension google-workspace.google-workspace-developer-tools`。Gemini CLIを利用する場合は `gemini extensions install https://github.com/googleworkspace/developer-tools`。

## 変更履歴

- 2026-12-23: 初回登録
