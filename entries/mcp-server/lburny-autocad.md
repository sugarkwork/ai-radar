---
name: "AutoCAD-MCP"
genre: "mcp-server"
url: "https://github.com/LBurny/autocad"
repo: "LBurny/autocad"
license: "MIT"
stars: 7
language: "Python"
created: "2026-10-14"
updated: "2026-10-16"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 42
size_kb: 2175
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明を根拠とする登録で、独立した実機検証は行っていない。READMEではCOM接続をAutoCAD 2026（release 25.1）で検証したと作者が記載。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139166534891110590"]
fetched_at: "2027-01-02T14:29:50.314654+00:00"
---

# AutoCAD-MCP

## 出来ること

- AutoCAD向けMCPサーバーとして、2D建築平面図の壁、ドア・窓、部屋、階段・リフト・設備・シャフト、グリッド、寸法、注釈などを作図するツール群をREADMEに記載。DXF出力、実行中のAutoCADへのCOM接続、AutoCADプラグイン経由の作図に対応すると説明している。描画のundo/redo、履歴、チェック、PNGプレビュー、シート設定とPDF出力の機能も記載されている。シート設定とPDF出力はDXFバックエンド専用とREADMEに明記。

## 目的・背景

- AIクライアントからAutoCADの2D建築平面図作成を支援するMCPサーバー。READMEは、幾何計算を共通化して複数バックエンドで同じ座標を使うこと、各ツール呼び出しを取り消し可能な描画ステップとして扱うことを設計説明としている。

## 依存関係

- READMEのインストール手順は `uv sync --extra preview`。`preview` extraはPNG出力に必要なmatplotlibを導入する。COMバックエンドはAutoCADを必要とし、READMEはpywin32経由のCOM接続と説明。プラグインバックエンドはAutoCADとプラグインのインストールを必要とする。DXFバックエンドはAutoCAD不要と記載。

## 実行条件

- stdio MCPに対応するクライアントで起動する構成をREADMEに掲載。Claude Code、Codex、OpenCodeの設定例があり、他のstdio MCPクライアントも同じ起動コマンドを使えると説明。COM接続はWindows上の実行中AutoCADを対象とし、作者はAutoCAD 2026（release 25.1）で確認したと記載。DXFバックエンドではAutoCADなしでDXFを生成できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv sync --extra preview` で依存関係を導入し、MCPクライアントに `uv --directory /path/to/AutoCAD-MCP run acadmcp` をstdioサーバーとして登録する。READMEにはClaude Code、Codex、OpenCodeの設定例がある。AIクライアントなしで試す場合は `uv run python examples/floor_plan_demo.py`（DXFとPNGプレビュー）または `uv run python examples/floor_plan_demo.py --com`（起動中のAutoCADへ作図）を実行する例を記載。

## 変更履歴

- 2027-01-02: 初回登録
