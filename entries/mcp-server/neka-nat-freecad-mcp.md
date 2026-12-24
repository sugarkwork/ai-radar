---
name: "FreeCAD MCP"
genre: "mcp-server"
url: "https://github.com/neka-nat/freecad-mcp"
repo: "neka-nat/freecad-mcp"
license: "MIT"
stars: 3847
language: "Python"
created: "2023-11-25"
updated: "2026-12-14"
forks: 456
open_issues: 57
commits_30d: 26
commit_cadence: "daily"
commits_90d: 98
size_kb: 13815
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:26:20.114380+00:00"
---

# FreeCAD MCP

## 出来ること

- FreeCADをClaude DesktopなどのMCPクライアントから操作し、モデルの作成・編集、Pythonスクリプトの実行、ドキュメントの検査、FEM解析を行えます。

## 目的・背景

- READMEは、FreeCADのCAD操作をMCPクライアントから行う構成を案内しています。FreeCAD内で動くアドオンと、クライアントが起動するMCPサーバーの2要素で構成されます。

## 依存関係

- FreeCADとuvまたはuvxが必要です。READMEのClaude Desktop接続例では、MCPサーバーの起動コマンドにuvxを指定しています。

## 実行条件

- FreeCADへアドオンを配置して再起動し、MCP AddonワークベンチでRPCサーバーを起動します。Claude Desktopの設定にサーバーエントリーを追加して再起動し、FreeCADをRPCサーバー起動状態で開いておきます。接続先はデフォルトでlocalhostです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、リポジトリをcloneし、addon/FreeCADMCPをFreeCADのアドオンディレクトリへコピー、FreeCADを再起動してMCP AddonワークベンチからRPCサーバーを起動、続いてClaude Desktopの設定へREADME記載のfreecadサーバー設定を追加して再起動する流れです。

## 変更履歴

- 2026-12-24: 初回登録
