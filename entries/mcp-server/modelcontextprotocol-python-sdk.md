---
name: "MCP Python SDK"
genre: "mcp-server"
url: "https://github.com/modelcontextprotocol/python-sdk"
repo: "modelcontextprotocol/python-sdk"
license: "MIT"
stars: 25261
language: "Python"
created: "2024-09-24"
updated: "2026-12-23"
forks: 4324
open_issues: 213
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23706
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arijitghosh02/status/2124420210182512819"]
fetched_at: "2026-12-26T23:08:26.114401+00:00"
---

# MCP Python SDK

## 出来ること

- MCPサーバーとクライアントをPythonで構築できる。サーバーはtools、resources、promptsを公開でき、stdio、Streamable HTTP、SSEに対応するとREADMEに記載。型ヒントからスキーマを生成し、引数を検証する機能も説明されている。

## 目的・背景

- READMEは、このSDKをLLMアプリケーション向けにデータや機能を標準化された方法で公開するMCPサーバー、およびMCPサーバーに接続するクライアントを作るための公式Python SDKと説明している。

## 依存関係

- READMEに記載された実行要件はPython 3.11以上。CLIコマンドを使う場合は `mcp[cli]` をインストールし、CLIが不要なら `mcp` のみをインストールする手順が示されている。

## 実行条件

- Python 3.11以上。READMEの例では `uv add "mcp[cli]"` または `pip install "mcp[cli]"` で導入し、サーバー例を `uv run mcp dev server.py` でMCP Inspectorから確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`from mcp.server import MCPServer` でサーバーを作成し、型ヒント付き関数に `@mcp.tool()` を付けてツールを定義する。`@mcp.resource("greeting://{name}")` でリソースも定義できる。ファイルを `server.py` として保存し、`uv run mcp dev server.py` で起動する。READMEは例として `add` ツールをInspectorから呼び出す手順を掲載している。

## 変更履歴

- 2026-12-26: 初回登録
