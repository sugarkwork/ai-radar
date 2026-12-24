---
name: "CAD-MCP Server"
genre: "mcp-server"
url: "https://github.com/daobataotie/CAD-MCP"
repo: "daobataotie/CAD-MCP"
license: "MIT"
stars: 807
language: "Python"
created: "2025-03-24"
updated: "2026-10-27"
forks: 124
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 5723
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2136055754096619697"]
fetched_at: "2026-12-24T11:47:50.835034+00:00"
---

# CAD-MCP Server

## 出来ること

- AutoCAD、GstarCAD、ZWCADをMCP経由で操作するCAD制御サーバーです。READMEでは、線・円・弧・楕円・矩形・ポリライン・文字・ハッチ・寸法の作成、レイヤー管理、図面の新規作成・開閉・保存、ブロック操作など35ツールを説明しています。エンティティ一覧からハンドルを取得し、ハンドルで詳細プロパティを照会できます。stdioとstreamable-httpの2種類の通信方式に対応すると記載されています。

## 目的・背景

- 自然言語の指示からCAD図面を作成・編集できるようにすることを目的とし、描画後に内容を照会して修正する流れをREADMEで説明しています。これは作者による機能説明で、独立した動作検証の結果ではありません。

## 依存関係

- README記載の依存パッケージは pywin32>=306、mcp>=1.12,<2、pydantic>=2.0.0、Pillow>=10.0.0 です。

## 実行条件

- READMEによるとWindows、AutoCAD・GstarCAD・ZWCADのいずれかがインストールされた環境、Python 3.10以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEの設定例に従って `src/config.json` のCAD種別や通信方式を設定します。直接起動する場合は `python src/server.py`、CLIとしてインストールする場合は `pip install -e .` の後に `cad-mcp` を実行します。MCPクライアント側のサーバー設定にPythonコマンドと `src/server.py` のパスを登録します。HTTP方式では `python src/server.py --transport streamable-http --port 8000` を使う例が示されています。

## 変更履歴

- 2026-12-24: 初回登録
