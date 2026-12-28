---
name: "RhinoMCP"
genre: "mcp-server"
url: "https://github.com/jingcheng-chen/rhinomcp"
repo: "jingcheng-chen/rhinomcp"
license: "MIT"
stars: 1287
forks: 117
open_issues: 4
size_kb: 14800
language: "Python"
created: "2025-03-22"
updated: "2026-12-26"
archived: false
commits_30d: 78
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125190191078064228"]
fetched_at: "2026-12-28T01:33:39.740266+00:00"
---

# RhinoMCP

## 出来ること

- MCP経由でAIアシスタントからRhino 3DとGrasshopperを操作するツール。READMEによると、Rhinoでは形状の作成・編集、ドキュメントやオブジェクトの読み取り、ビューポートのキャプチャ、RhinoコマンドやRhinoScript-Python、RhinoCommon C#の実行に対応。Grasshopperではコンポーネント検索、配置、接続、スライダー等の値設定、定義の実行と警告・エラーの取得に対応する。これらはREADMEに記載された機能で、独立した動作検証は行っていない。

## 目的・背景

- RhinoおよびGrasshopperでのモデリングや定義作成を、AIアシスタントとの自然言語のやりとりから行うためのMCP接続を提供する。

## 依存関係

- RhinoプラグインとMCPサーバーを使用する。READMEのクイックスタートでは、AIクライアントからサーバーを起動する手段としてuvのuvxを案内している。

## 実行条件

- README記載の対象はRhino 8のWindowsまたはmacOS環境。プラグインにはRhino 8.20以降と.NET 8が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- RhinoのTools → Package Managerで「rhinomcp」を検索してインストールし、Rhinoを再起動する。利用するAIクライアントにMCPサーバーを登録し、Rhinoを開いてコマンドラインでmcpstartを実行する。READMEにはCodex向けの例として `codex mcp add rhino --env RHINO_MCP_HOST=127.0.0.1 -- uvx rhinomcp@latest` が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
