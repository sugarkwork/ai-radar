---
name: "Excel MCP Server"
genre: "mcp-server"
url: "https://github.com/haris-musa/excel-mcp-server"
repo: "haris-musa/excel-mcp-server"
stars: 4433
forks: 517
open_issues: 6
size_kb: 3494
language: "Python"
created: "2025-02-12"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 77
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/laogeai/status/2122896446613791188"]
fetched_at: "2026-12-23T11:36:46.313534+00:00"
---

# Excel MCP Server

## 出来ること

- Claude、Cursor、VS Code Copilot、CodexなどからExcelファイルを作成・読み取り・編集できるMCPサーバー。READMEによると、グラフ、PivotTable、スライサー、数式、条件付き書式、データ検証などを扱う。Microsoft Excelのインストールは不要。VBA書き込みは明示的な有効化が必要で、サーバーはマクロを実行しないと説明されている。

## 目的・背景

- AIクライアントからMCP経由でExcelブックを操作するためのツール。READMEではopenpyxlを基盤とし、数式をExcelなしで計算する組み込みエンジンも説明している。

## 依存関係

- READMEではopenpyxlを使用。クイックスタートにはuvが必要で、クライアントからuvxでサーバーを起動する。

## 実行条件

- Windows、macOS、Linuxに対応するとREADMEに記載。対象形式は.xlsx、.xlsm、.xltx、.xltm。--allow-dirでアクセス先を限定できる。読み取り専用は--read-onlyで指定する。HTTPは既定でlocalhostのみ待ち受ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、Codexでは次のコマンドを実行する。パスは対象ブックのフォルダーに置き換える。

```bash
codex mcp add excel -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks
```

Cursorでは ~/.cursor/mcp.json の mcpServers にREADME記載の設定を追加する。

## 変更履歴

- 2026-12-23: 初回登録
