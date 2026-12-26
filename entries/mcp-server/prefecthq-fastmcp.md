---
name: "FastMCP"
genre: "mcp-server"
url: "https://github.com/PrefectHQ/fastmcp"
repo: "PrefectHQ/fastmcp"
license: "Apache-2.0"
stars: 29130
language: "Python"
created: "2024-11-30"
updated: "2026-12-26"
forks: 2823
open_issues: 103
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 89363
archived: false
flags: ["unverified"]
risk_notes: "READMEでは投稿にある最新リリース v4.2.9 とその日付を確認できないため、リリース情報は採用していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132542322852438051"]
fetched_at: "2026-12-26T14:42:31.542675+00:00"
---

# FastMCP

## 出来ること

- MCPサーバー、クライアント、対話型アプリを作成できる。Python関数をMCPツールとして公開し、ツールのスキーマ、検証、ドキュメントを自動生成するとREADMEは説明している。

## 目的・背景

- Model Context Protocol（MCP）を使い、LLMからツールやデータへ接続するアプリケーションを構築するためのフレームワーク。

## 依存関係

- READMEの基本例はPythonの `fastmcp` パッケージを使用する。READMEはuvによる追加方法として `uv add fastmcp` を案内している。

## 実行条件

- READMEの例はPythonで `FastMCP` をインポートし、ツール関数を定義して `mcp.run()` を呼び出す。READMEにはこの例のPythonバージョンやOS要件の記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い `uv add fastmcp` で追加する。`from fastmcp import FastMCP` でサーバーを作成し、`@mcp.tool` を付けた関数を定義して `mcp.run()` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
