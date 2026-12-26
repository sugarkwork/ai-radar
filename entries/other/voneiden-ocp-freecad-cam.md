---
name: "ocp-freecad-cam"
genre: "other"
url: "https://github.com/voneiden/ocp-freecad-cam"
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを実験的とし、生成G-codeの確認を推奨している。Pocket3Dは動作せず、VCarveは不安定なツールパスを生成する場合があると記載。実機での動作は未確認。"
repo: "voneiden/ocp-freecad-cam"
stars: 79
forks: 7
open_issues: 10
size_kb: 492
language: "Python"
created: "2023-06-06"
updated: "2026-11-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132133846200315984"]
fetched_at: "2026-12-26T23:32:09.591382+00:00"
---

# ocp-freecad-cam

## 出来ること

- FreeCADのPath workbenchをfluentなPython APIで利用し、OCPのTopoDS_ShapeオブジェクトやCadQuery・Build123dのラッパーからパラメトリックなツールパスを生成する。これはREADMEの説明であり、生成結果の実機検証は行っていない。

## 目的・背景

- READMEは、キーボードからPython APIを通じてツールパスを生成できるようにするプロジェクトと説明している。

## 依存関係

- READMEによると、実行時依存関係は自動インストールされない。CadQuery、Build123d、OCPのいずれかの組み合わせと、FreeCADモジュールが必要。

## 実行条件

- READMEはFreeCAD付属のPythonインタプリタを推奨している。記載された対応表では、FreeCAD 1.1.4はPython 3.11とocp-freecad-cam v2.0.3（dev）、FreeCAD 1.0.1–1.0.2はPython 3.11とv1.1.0（EOL）、FreeCAD 0.21はPython 3.10とv0.9.4（EOL）。週次版は作業中。Linux AppImageを使ったvenv導入例とWindows 7z利用時の設定例もREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux AppImage例では、FreeCAD AppImageを展開し、同梱Pythonから `venv --system-site-packages` を作成してFreeCADのlibディレクトリを `.pth` に登録し、venvを有効化して `pip install cadquery build123d ocp-freecad-cam` を実行する。その後 `python -c "import FreeCAD"` でインポートを確認する。これはREADME掲載手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
