---
name: "mesh2cad"
genre: "other"
url: "https://github.com/emirmrkaljevic/mesh2cad"
repo: "emirmrkaljevic/mesh2cad"
license: "MIT"
stars: 199
language: "Python"
created: "2026-10-13"
updated: "2026-12-25"
forks: 11
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2104
archived: false
flags: ["unverified"]
risk_notes: "対象はプレート、ブラケット、穴・スロット等を持つ単純な機械部品。スキャン、彫刻形状、自由曲面には対応しない。作者はOriginal Prusa i3 MK3Sの6部品で正確に変換できたと記載しているが、これは独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:18:53.052115+00:00"
---

# mesh2cad

## 出来ること

- STL・OBJ・PLYの単純な機械部品メッシュから、編集可能なパラメトリックCADを生成する。STEPソリッドに加え、寸法を名前付きパラメータとして記したCadQuery、OpenSCAD、FreeCAD用スクリプトを出力する。MCPサーバーとしても動作する。

## 目的・背景

- メッシュ形状を、寸法を編集できるCAD形状やスクリプトに変換するツール。READMEはプレート、ブラケット、穴・スロット・ボス・フィレット等を持つ単純な機械部品を対象としている。

## 依存関係

- READMEではMCPサーバーに`mcp` extra、生成スクリプトの実行・検査に`cadquery` extraを案内している。OpenSCADとFreeCADは別途インストールする。詳細な依存関係はREADMEからは確認できない。

## 実行条件

- Pythonパッケージとして`pip install mesh2cad`で導入する。UbuntuまたはDebianでシステムPythonへのpipインストールが拒否される場合、READMEはpipxまたはvenvを案内している。MCPサーバーは`pip install "mesh2cad[mcp]"`の後、`mesh2cad mcp`でstdio上に起動する。作者の説明ではフィット処理はローカルで実行され、データはアップロードされない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `mesh2cad convert plate.stl --cadquery plate.py`で変換し、CadQueryスクリプトを出力する。続けて`mesh2cad edit plate.py --set hole_grid_1_d=8 --in-place -o plate.step`を実行すると、例では4穴グリッドの直径を8 mmに設定してスクリプトを書き換え、STEPを出力する。

## 変更履歴

- 2026-12-26: 初回登録
