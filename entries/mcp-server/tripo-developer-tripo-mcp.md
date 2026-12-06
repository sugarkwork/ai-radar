---
name: "Tripo MCP Server"
genre: "mcp-server"
url: "https://github.com/Tripo-Developer/tripo-mcp"
repo: "Tripo-Developer/tripo-mcp"
license: "MIT"
language: "Python"
created: "2025-03-21"
updated: "2025-04-14"
forks: 32
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 123
archived: false
flags: ["unverified"]
risk_notes: "READMEはプロジェクトをalphaとし、現時点の対応をTripo Blender Addon連携としている。手順の実用性・再現性は未確認。"
stars: 245
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:44:08.088854+00:00"
---

# Tripo MCP Server

## 出来ること

- 公式READMEによると、TripoのAPIをMCP経由でAIアシスタントにつなぎ、自然言語から3Dアセットを生成してBlenderに取り込める。READMEはClaudeなどMCP対応アシスタントとの互換性を記載している。

## 目的・背景

- AIアシスタントからTripo AIを利用するためのMCPインターフェース。READMEではプロジェクトをalphaと説明し、現在の対応はTripo Blender Addon連携としている。

## 依存関係

- README記載の前提はPython 3.10以降、Blender、Tripo AI Blender Addon、Claude for DesktopまたはCursor IDE。セットアップ手順ではuvのインストールも案内されている。

## 実行条件

- Tripo AI Blender Addonをインストールし、Claude DesktopまたはCursorでMCPサーバーを設定する。利用時はBlenderでAddonを有効にしてBlender MCPサーバーを起動し、CursorまたはClaudeから依頼する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Tripo AI Blender Addonをインストールする。2. `pip install uv`を実行する。3. CursorのMCP設定にREADME記載の`tripo-mcp`サーバー設定を追加する。4. BlenderでAddonを有効にし、Blender MCPサーバーを起動する。5. CursorまたはClaudeから自然言語で3Dモデル生成を依頼する。

## 変更履歴

- 2026-12-06: 初回登録
