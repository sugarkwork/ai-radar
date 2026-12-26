---
name: "AutoCAD MCP Pro"
genre: "mcp-server"
url: "https://github.com/U-C4N/Autocad-MCP"
repo: "U-C4N/Autocad-MCP"
stars: 713
forks: 138
open_issues: 0
size_kb: 14150
language: "Python"
created: "2026-04-27"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132914735637225730"]
fetched_at: "2026-12-26T07:41:19.069641+00:00"
---

# AutoCAD MCP Pro

## 出来ること

- AIエージェント向けにAutoCAD図面を作成・編集するMCPサーバー。Windowsでは起動中または新規起動したAutoCADを操作し、macOS/LinuxではAutoCADなしでDXFを編集できる。READMEには機械部品、建築平面図、P&IDの作例と、作図、要件検証、批評、修正、納品のワークフローが掲載されている。READMEのリリーススナップショットでは260 tools、13 resources、5 prompt templatesと記載。

## 目的・背景

- AIエージェントが設計図を作成し、図形上で要件を測定してファイルを渡すためのAutoCAD自動化サーバーとして説明されている。

## 依存関係

- READMEの表では基本構成にfastmcp、ezdxf、pydanticを記載。任意の`[com]` extraはpywin32とPillow、`[pdf]`はmatplotlib、`[office]`はopenpyxlを追加する。Claude Codeプラグイン経由の導入例はuvを必要とすると記載。

## 実行条件

- Python 3.11以上。WindowsではAutoCADのライブ操作に`[com]` extraを使用。macOS/LinuxはAutoCADなしでDXFを扱える。Windowsでも`AUTOCAD_MCP_BACKEND=ezdxf`でDXFバックエンドを選べる。基本構成はレンダリングなし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "autocad-mcp-pro[com,pdf,office]"`で導入し、`autocad-mcp try flange`でAutoCADなしのデモ部品を作成する。MCPクライアントにはREADME記載の例に従って`autocad-mcp`をサーバーとして設定する。

## 変更履歴

- 2026-12-26: 初回登録
