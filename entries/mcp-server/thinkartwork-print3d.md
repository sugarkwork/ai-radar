---
name: "Print3D"
genre: "mcp-server"
url: "https://github.com/ThinkArtWork/Print3D"
repo: "ThinkArtWork/Print3D"
license: "MIT"
stars: 20
language: "Python"
created: "2026-11-13"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 75
commit_cadence: "daily"
commits_90d: 100
size_kb: 2308
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2131602806008418377"]
fetched_at: "2026-12-27T12:42:15.856613+00:00"
---

# Print3D

## 出来ること

- 公式READMEによると、Print3DはMCP経由で3Dモデル作成、モデル検査、切片、プリンター制御を行う自托管サービス。build123dによるパラメトリックCAD、Blender bpyスクリプト、既存STL・STEP等の入力、モデルの分割・組み立て確認、印刷可能性のヒューリスティック検査、OrcaSlicer・PrusaSlicer・Bambu Studioとの切片連携、Moonraker/Klipper・OctoPrint・Bambu LAN・PrusaLink等への印刷連携を記載している。機能や効果の記述はREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、自然言語の依頼から印刷用モデルを作成し、検査・切片・プリンターへの送信までをAgentから扱う用途を掲げている。精密寸法の部品にはbuild123d、複雑形状にはBlender等を使う構成を説明している。

## 依存関係

- READMEにはPython 3.11以上が必要とある。build123d、Sculta、FreeCAD、Blenderなどの建模エンジンや外部アプリは選択する経路により必要で、READMEはserveやMCPツールがこれらを自動インストールしないと説明している。READMEには3MF編集用の依存関係としてnetworkxの追加も記載されている。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windows 10/11 x64、Python 3.11以上。MCP stdioとstreamable HTTPを提供する。プリンター接続、建模エンジン、クラウドまたはローカル生成モデルなどは選択した機能に応じて別途設定・用意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、まず`print3d engines`でエンジン状態を確認し、必要に応じて`print3d engines install ...`で自動インストール可能なエンジンを導入する手順を案内している。FreeCADはダウンロード先の提示のみ。MCPサーバーをAgentに接続し、`route`で利用可能な経路を確認してからモデル作成・検査・切片等のツールを使う。具体的な設定とツール引数はREADMEが案内する使用手冊を参照。

## 変更履歴

- 2026-12-27: 初回登録
