---
name: "Roblox Studio MCP Server"
genre: "mcp-server"
url: "https://github.com/Roblox/studio-rust-mcp-server"
repo: "Roblox/studio-rust-mcp-server"
license: "MIT"
stars: 514
language: "Rust"
created: "2025-05-09"
updated: "2026-04-03"
forks: 105
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 121
archived: true
flags: ["unverified"]
risk_notes: "READMEは本サーバーが積極的に開発されていないと明記し、Roblox Studio内蔵MCPサーバーを推奨しています。README記載の動作や手順は独立実測していません。第三者ツールが開いたplaceの読み書きを行うため、データの取扱いは各ツールの規約に依存します。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131263962922529224"]
fetched_at: "2026-12-27T21:09:06.292500+00:00"
---

# Roblox Studio MCP Server

## 出来ること

- Roblox StudioとClaude DesktopやCursorなどのMCPクライアントを接続し、Studio上でコード実行、Creator Storeからのモデル挿入、コンソール出力取得、プレイモードやサーバーの開始・停止、プレイ中のスクリプト実行、Studioモード取得を行うツールを提供する。READMEでは本リポジトリをMCPのリファレンス実装と説明している。

## 目的・背景

- Studioのプラグインがサーバーへlong pollingし、Rust製MCPサーバーがstdio transportでClaudeと通信する構成。READMEによると、現在は積極的に開発されておらず、Roblox Studio内蔵MCPサーバーへの継続的な開発投資に移行している。ソースコードと過去のリリースは既存ワークフローや参照用に残されている。

## 依存関係

- README記載の構成要素は、axumを使うWebサーバー、rmcpサーバー、Roblox Studioプラグイン。ビルド手順ではRustをインストールする。利用にはRoblox StudioとMCPクライアントが必要。

## 実行条件

- READMEの自動セットアップ対象はClaude DesktopとCursor。リリースバイナリを使う場合は対応プラットフォーム向けの配布物を取得して実行し、Studioとクライアントを再起動する。手動設定ではMCPクライアント設定に実行ファイルのパスと--stdioを指定する。ソースから構築する場合はRustを用意してリポジトリのルートでcargo runを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: Roblox StudioとClaude DesktopまたはCursorを一度起動しておき、両方を終了する。公式Releasesから対象プラットフォームの最新配布物を取得し、必要なら展開してインストーラーを実行する。その後Studioとクライアントを再起動する。StudioのPluginsタブにMCPプラグインが表示され、コンソールに「The MCP Studio plugin is ready for prompts.」が出ることを確認する。Studioでplaceを開き、クライアントから依頼を送り、コンソールやExplorer、画面で結果を確認する。

## 変更履歴

- 2026-12-27: 初回登録
