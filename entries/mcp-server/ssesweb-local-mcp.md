---
name: "LocalMCP"
genre: "mcp-server"
url: "https://github.com/ssesweb/local-mcp"
repo: "ssesweb/local-mcp"
license: "Apache-2.0"
stars: 606
language: "JavaScript"
created: "2026-12-03"
updated: "2026-12-28"
forks: 77
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 61944
archived: false
flags: ["unverified"]
risk_notes: "READMEは、secret-key付き接続URLで許可フォルダにアクセスできると説明し、URLを非公開にするよう案内しています。接続URLの管理が必要です。README記載の機能・対応環境は独立検証していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:33.239871+00:00"
---

# LocalMCP

## 出来ること

- 公式READMEによると、MCP経由で許可されたローカルフォルダのファイル検索・読み書き、コマンド実行、アプリ操作などを行えます。Gemini、ChatGPT、Muse、Grok Botとの接続を案内しています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- READMEはLocalMCPを「Zero-server LocalMCP — for every local AI」と説明し、ローカル環境の機能をMCPとして公開する用途を掲げています。

## 依存関係

- READMEの接続手順では、LocalMCPを起動してConnector URLをコピーし、対応するAIクライアントに貼り付けます。追加の依存関係は、提示されたREADME本文から確認できません。

## 実行条件

- READMEにはWindows x64用インストーラーとポータブル版、macOS Apple Silicon版が掲載されています。Linux x64のデスクトップ版はComing soon、Android版はPreviewと記載されています。Windows/macOS/Linux向けのCLI利用にも言及がありますが、必要なランタイム等の詳細は提示された本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従ってLocalMCPを起動します。2. 「Copy Connector URL」で接続URLをコピーします。3. GeminiのCustomize、ChatGPTのCustom MCP、またはMuseなどのクライアントにURLを設定します。4. クライアントからLocalMCPのツールを利用します。READMEはsecret-key付きURLを許可フォルダへのアクセス手段として説明し、URLを非公開にするよう案内しています。

## 変更履歴

- 2026-12-28: 初回登録
