---
name: "MatrixMedia（矩媒）"
genre: "mcp-server"
url: "https://github.com/hanliang97/MatrixMedia"
repo: "hanliang97/MatrixMedia"
license: "GPL-2.0"
stars: 1975
language: "JavaScript"
created: "2026-03-21"
updated: "2026-12-10"
forks: 302
open_issues: 18
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 12447
archived: false
flags: ["unverified"]
risk_notes: "投稿はHTTP API、MCP Server、CLIの利用を紹介しているが、READMEではHTTP APIはGUI起動後に利用する説明で、MCP Serverは別途ビルド・設定が必要。投稿記載の各機能・対応範囲は独立実測していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/bkdgiffug/status/2121173725114671502"]
fetched_at: "2026-12-10T14:19:47.706266+00:00"
---

# MatrixMedia（矩媒）

## 出来ること

- 公式READMEによると、ElectronのGUIとCLIで動画を複数プラットフォームへ公開でき、CLI公開は抖音、快手、百家号、哔哩哔哩、头条、视频号、小红书、番茄视频の8プラットフォームに対応。HTTP APIとMCP Serverも案内されている。READMEにはMCP ServerをビルドしてMCP対応ツールから利用する手順がある。

## 目的・背景

- 公式READMEは、自媒体の複数アカウント・複数プラットフォームへの動画配信と、GUI・CLI・HTTP API・MCPによる操作を目的として説明している。

## 依存関係

- READMEのMCP Server手順ではNode.js、npmを使い、`mcp`ディレクトリで依存関係をインストールしてビルドする。

## 実行条件

- READMEによると、対応OSはWindowsとmacOS。MCP Serverの設定例はstdio transport対応のClaude Desktop、Cursor、Cline向け。利用するAIツール側でMATRIXMEDIA_DIRをリポジトリの絶対パスに設定する。全プラットフォームのログインはGUIで先に済ませる必要があり、MCPは無頭stdio環境のためQRコードログイン画面を表示できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMCP Server手順：1. `cd mcp && npm install && npm run build` を実行。2. MCP対応AIツールの設定に `command` を `node`、`args` を `["<MATRIXMEDIA_DIR>/mcp/dist/index.js"]` とし、環境変数 `MATRIXMEDIA_DIR` にリポジトリの絶対パスを指定する。3. AIツールを再起動する。利用前にGUIで各プラットフォームへログインする。

## 変更履歴

- 2026-12-10: 初回登録
