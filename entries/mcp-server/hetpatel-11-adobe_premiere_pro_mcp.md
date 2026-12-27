---
name: "MCP Bridge for Adobe Premiere Pro"
genre: "mcp-server"
url: "https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP"
repo: "hetpatel-11/Adobe_Premiere_Pro_MCP"
license: "MIT"
stars: 1146
language: "TypeScript"
created: "2025-07-07"
updated: "2026-12-19"
forks: 194
open_issues: 38
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 22
size_kb: 26864
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cryptowluha/status/2132179698633568379"]
fetched_at: "2026-12-27T02:28:12.344285+00:00"
---

# MCP Bridge for Adobe Premiere Pro

## 出来ること

- READMEでは、MCP経由でローカルのAdobe Premiere Proプロジェクトを操作できると説明されています。284個のPremiereツールを`search_tools`と`invoke_tool`経由で利用し、13個のcontext resourceと10個のguided promptを備えると記載されています。対応範囲として、プロジェクト設定、素材取り込み、タイムライン編集、エフェクト、字幕、音声、書き出しなどが挙げられています。

## 目的・背景

- Premiere Proの操作をCodex、Claude Code、Claude DesktopなどのMCPクライアントから行うためのローカルブリッジです。READMEではCEPパネルを本番利用向けの接続方式として案内しています。

## 依存関係

- README記載の基本要件はNode.js 20以上、Adobe Premiere Pro 2020以上です。Premiere Pro、MCPクライアント、パッケージは同じコンピューターに置く必要があります。

## 実行条件

- READMEの導入手順は、`npm install -g adobe-premiere-pro-mcp`、`premiere-pro-mcp --install-cep`、`premiere-pro-mcp --doctor`の順です。その後Premiere Proを再起動し、`Window > Extensions > Premiere Pro MCP`からパネルを開いてブリッジを起動します。MCP操作中はCEPパネルを開いておく必要があります。READMEはmacOSとWindowsを記載し、Premiere Pro 26.0での利用・テストにも言及しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20以上とPremiere Pro 2020以上を用意します。
2. `npm install -g adobe-premiere-pro-mcp`を実行します。
3. `premiere-pro-mcp --install-cep`、続けて`premiere-pro-mcp --doctor`を実行します。
4. Premiere Proを再起動し、`Window > Extensions > Premiere Pro MCP`を開いてブリッジを起動します。
5. MCPクライアントから`verify_premiere_connection`を実行して接続を確認します。

## 変更履歴

- 2026-12-27: 初回登録
