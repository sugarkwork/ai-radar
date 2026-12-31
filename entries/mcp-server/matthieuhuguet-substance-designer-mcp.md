---
name: "Substance Designer MCP"
genre: "mcp-server"
url: "https://github.com/matthieuhuguet/substance-designer-mcp"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順・対応条件は作者の説明に基づき、独立した実機検証はしていません。Substance 3D Designer 15.x（15.0.3でテストと記載）、ブリッジ用Python 3.12以上、uv、MCP対応クライアントが必要です。"
repo: "matthieuhuguet/substance-designer-mcp"
stars: 79
forks: 16
open_issues: 1
size_kb: 141
language: "Python"
created: "2026-02-19"
updated: "2026-05-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138236161277771878"]
fetched_at: "2026-12-31T00:41:18.726619+00:00"
---

# Substance Designer MCP

## 出来ること

- READMEによると、MCP対応AIクライアントからSubstance 3D Designerのグラフを調べ、作成・編集できます。ノードの作成、接続、パラメータ設定、PBR素材グラフやハイトマップ専用グラフの一括作成、既存グラフへのレシピ適用に対応すると説明されています。レシピは79種と記載されています。

## 目的・背景

- READMEでは、AIクライアントからDesignerのPython APIを操作する構成として、Python製MCPブリッジとDesigner内プラグインを紹介しています。ブリッジとプラグインはlocalhostのTCPポート9881で通信し、プラグインはDesigner API呼び出しをQtメインスレッドへ渡すと説明されています。

## 依存関係

- README記載の要件はAdobe Substance 3D Designer 15.x、ブリッジ用Python 3.12以上、uv（またはpipでの依存導入）、MCP対応クライアント（Claude Code、Claude Desktop、Cursor）です。プラグインはDesigner内のPython 3.11環境で動作する構成と記載されています。

## 実行条件

- READMEにはWindowsのDesignerユーザースクリプトディレクトリへのプラグイン配置、`server/`での`uv sync`または`pip install "mcp[cli]>=1.4.1"`、MCPクライアント設定の手順があります。Designerを先に起動し、プラグインがTCPポート9881で待ち受けてからクライアントを起動する必要があるとされています。Designer 15.xのAPI制約として、ツール呼び出しを並列にしないこと、ノード定義やポートIDの検証、`arrange_nodes()`を避けて`move_node()`を使うことなども記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のWindowsユーザースクリプトディレクトリに`plugin/`内のファイルを配置します。2. `server/`で`uv sync`（または記載のpipコマンド）を実行します。3. MCPクライアントにREADMEの例を参考にブリッジ起動設定を追加します。4. Designerを起動してからMCPクライアントを起動します。接続後、READMEの例では`build_material_graph`で素材グラフを作成し、`list_recipes`でレシピを確認できます。

## 変更履歴

- 2026-12-31: 初回登録
