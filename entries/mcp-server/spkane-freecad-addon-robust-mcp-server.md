---
name: "FreeCAD Robust MCP Server"
genre: "mcp-server"
url: "https://github.com/spkane/freecad-addon-robust-mcp-server"
repo: "spkane/freecad-addon-robust-mcp-server"
license: "Apache-2.0"
stars: 309
language: "Python"
created: "2026-01-03"
updated: "2026-12-25"
forks: 68
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 12522
archived: false
flags: ["unverified"]
risk_notes: "元投稿は170 tool functionsとしていますが、READMEの記載は150+ toolsです。READMEは個別ツール一覧を別資料に案内しており、投稿にある個数や個別機能の範囲はREADMEだけでは確認できません。ブリッジは接続したクライアントから受け取ったPythonをFreeCAD利用者の権限で実行するとREADMEに記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131929093344235611"]
fetched_at: "2026-12-27T06:00:30.215252+00:00"
---

# FreeCAD Robust MCP Server

## 出来ること

- 公式READMEによると、FreeCADのPart、PartDesign、Sketcher、スプレッドシート等を使ったモデリング、CAMジョブとツールパスの作成・確認・シミュレーション・加工データのエクスポート、ドキュメントやオブジェクト等の管理、対応する形式のインポート・エクスポートを扱います。サーバーは150以上のツールを提供するとREADMEにあります。個別ツールの一覧・パラメーター・例はREADMEから別のツール資料へ案内されています。

## 目的・背景

- READMEでは、MCP対応アシスタントとFreeCADを統合し、3Dモデル、マクロ、ワークベンチのAI支援による開発・デバッグを可能にするサーバーとして説明されています。

## 依存関係

- README記載の利用条件はFreeCAD 1.0.2以上（1.1.4以上を推奨）、Python 3.11以上、MCP対応アシスタントです。FreeCAD内にRobust MCP Bridgeを導入し、ローカルのサーバーと接続します。

## 実行条件

- READMEのQuick Startでは、FreeCADでTools > Addon ManagerからRobust MCP Bridgeを導入し、Python 3.11以上の仮想環境にpipでサーバーをインストール、ブリッジとのペアリング後にFreeCAD上でブリッジを起動し、アシスタントにローカルstdio MCPサーバーとして登録する手順を案内しています。macOS/LinuxとWindows PowerShellの例、Codex、Claude Desktop、Claude Code、Cursorの設定例があります。GUIを必要とする画面・ビュー操作もあり、ヘッドレス利用と区別されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、(1) FreeCADのAddon ManagerからRobust MCP Bridgeを導入、(2) macOS/LinuxまたはWindowsの例に沿ってPython 3.11以上の仮想環境を作成しpipでfreecad-robust-mcpをインストール、(3) freecad-mcp --pair-bridgeを実行、(4) FreeCADでRobust MCP Bridgeワークベンチを選びStart MCP Bridgeをクリック、(5) アシスタントのMCP設定に実行ファイルのパスを登録します。

## 変更履歴

- 2026-12-27: 初回登録
