---
name: "Stealth Browser MCP"
genre: "mcp-server"
url: "https://github.com/vibheksoni/stealth-browser-mcp"
repo: "vibheksoni/stealth-browser-mcp"
license: "MIT"
stars: 3451
language: "Python"
created: "2025-08-09"
updated: "2026-12-23"
forks: 420
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 38
size_kb: 23294
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は97ツール・最小20ツールとしているが、確認した公式READMEは101ツール・最小21ツールと記載。 投稿では97ツール・最小20ツールと説明されているが、確認したREADMEは101ツール・最小21ツールと記載。Cloudflare等への対応はREADME上の作者報告で、サイトや環境によって結果が異なるとされており、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135933229920088299"]
fetched_at: "2026-12-24T15:01:10.067391+00:00"
---

# Stealth Browser MCP

## 出来ること

- MCP互換のAIエージェントからChrome系ブラウザーを操作するサーバー。READMEによると、ナビゲーション、CDP実行、要素操作、ネットワーク調査など101個のツールを提供し、最小構成では21個を読み込める。CloudflareやQueue-It形式の課題をテストで通過したとの作者報告があるが、サイト、地域、ブラウザー版、検知側の版で結果が変わると説明されている。

## 目的・背景

- AIエージェントによるブラウザー操作・自動化向け。READMEには、ページ要素の取得、ネットワーク通信の調査、CDPによる操作などの用途が記載されている。

## 依存関係

- README記載の主要依存はnodriver、Chrome DevTools Protocol、FastMCP。pipx経由の導入ではPyPIパッケージ `browserstealthmcp` を使う。READMEは別プロジェクトが `stealth-browser-mcp` のPyPI名を使用しているため、その名前でインストールしないよう案内している。

## 実行条件

- Python 3.10以上とChrome、Chromium、またはMicrosoft Edgeが必要。READMEはWindows、macOS、Linux、Docker、CI環境への対応を掲げている。MCPクライアントにはサーバーコマンドまたはstdio形式の設定を追加する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pipx install browserstealthmcp` で導入する。2. MCPクライアントに `stealth-browser-mcp` コマンドを登録する。READMEにはClaude CLIの例と、`mcpServers` JSON設定例がある。3. クライアントを再起動し、例として `https://example.com` への移動とスクリーンショット取得をエージェントに依頼する。

## 変更履歴

- 2026-12-24: 初回登録
