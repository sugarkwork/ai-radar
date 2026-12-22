---
name: "Cinema4D MCP"
genre: "mcp-server"
url: "https://github.com/ttiimmaacc/cinema4d-mcp"
repo: "ttiimmaacc/cinema4d-mcp"
license: "MIT"
stars: 153
language: "Python"
created: "2025-03-13"
updated: "2026-03-07"
forks: 27
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 296
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122601302618251518"]
fetched_at: "2026-12-22T17:33:03.386416+00:00"
---

# Cinema4D MCP

## 出来ること

- READMEでは、Cinema 4DをClaudeに接続し、シーン情報の取得、オブジェクト作成・変更、カメラや照明、マテリアル、MoGraph、物理、レンダリングなどを操作するツールを提供すると説明されています。これはREADME記載の機能説明であり、独立した動作確認ではありません。

## 目的・背景

- Cinema 4D内で動くソケットサーバーのプラグインと、MCPプロトコルを実装するPythonサーバーの2要素で、ClaudeからCinema 4Dを操作する構成です。

## 依存関係

- README記載の前提はCinema 4D（R2024以降を推奨）と、MCPサーバー用のPython 3.10以上です。

## 実行条件

- Cinema 4Dにプラグインを配置してソケットサーバーを起動し、Claude Desktopの設定にMCPサーバーを登録して再起動する手順がREADMEにあります。READMEはrender_frameについて、大きな解像度ではメモリ制限により失敗する場合があると記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneしてディレクトリへ移動し、`pip install -e .`を実行。`c4d_plugin/mcp_server_plugin.pyp`をCinema 4Dのプラグインフォルダへコピーし、Cinema 4DのExtensions > Socket Server PluginからStart Serverを押します。Claude Desktopの設定ファイルにREADME例の`mcpServers.cinema4d`設定を追加し、Cinema 4D上のソケットサーバーを起動した状態でClaude Desktopを再起動します。READMEに掲載された設定例は開発・未公開サーバー向けです。

## 変更履歴

- 2026-12-22: 初回登録
