---
name: "WEPPY Roblox AI Toolkit"
genre: "mcp-server"
url: "https://github.com/hope1026/weppy-roblox-mcp"
repo: "hope1026/weppy-roblox-mcp"
license: "unknown"
stars: 100
language: "PowerShell"
created: "2026-01-26"
updated: "2026-12-27"
forks: 13
open_issues: 0
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 76488
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスが確認できず、API応答のライセンス値もunknown。利用条件は不明。機能説明はREADME上の作者の記述で、独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131263962922529224"]
fetched_at: "2026-12-27T21:10:43.107218+00:00"
---

# WEPPY Roblox AI Toolkit

## 出来ること

- READMEの説明では、WEPPY MCP ServerがAIクライアントとWEPPY Roblox Studio Pluginを接続し、Studio内のインスタンス、スクリプト、プロパティ、地形などを作成・変更する。最大5つのStudioウィンドウを開いて複数Placeを扱う機能や、画像をAsset Libraryに保存しRoblox Open Cloud経由でアップロードしてAsset URIを適用する手順も記載されている。これらはREADMEに記載された機能説明で、独立した動作確認ではない。

## 目的・背景

- READMEでは、外部AIエージェントからRoblox Studio内のDataModel等を直接見たり変更したりできない課題に対し、MCP ServerとStudio Pluginを接続する構成を説明している。

## 依存関係

- README記載の要件はNode.js 22以降、Roblox Studio、Windows 10以降またはmacOS 12以降。AIクライアント接続にはMCP互換クライアントを使用する。

## 実行条件

- READMEは、ワンライン導入または手動登録後にAIアプリを再起動し、Roblox Studioを再起動する手順を案内している。手動登録用のサーバーコマンドは `npx -y @weppy/roblox-mcp@latest`。クライアントごとの追加条件として、Dola DesktopはPro modeとLocal computerが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内するWeb Install Page（https://weppyai.com/en/install）でOS向けのワンラインコマンドを確認して実行し、AIアプリとRoblox Studioを再起動する。手動の場合はMCPクライアントに `npx -y @weppy/roblox-mcp@latest` を登録する。

## 変更履歴

- 2026-12-27: 初回登録
