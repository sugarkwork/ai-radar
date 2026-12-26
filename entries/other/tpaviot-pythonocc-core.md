---
name: "pythonocc-core"
genre: "other"
url: "https://github.com/tpaviot/pythonocc-core"
repo: "tpaviot/pythonocc-core"
license: "LGPL-3.0"
stars: 2014
language: "SWIG"
created: "2014-08-25"
updated: "2026-12-01"
forks: 409
open_issues: 298
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 50
size_kb: 109275
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2132583109724148050"]
fetched_at: "2026-12-26T13:40:04.555085+00:00"
---

# pythonocc-core

## 出来ること

- OpenCascade Technologyのモデリングカーネルを基盤に、Pythonから3Dモデリングやデータ交換を行うためのライブラリです。READMEはPythonからOpenCascadeのC++クラスの大部分へアクセスできること、tkinter・PyQt・PySide・wxPython、Webブラウザー、Jupyterでの3D表示、IGES・STEP・STL・PLY・OBJ・GLTFのデータ交換を挙げています。

## 目的・背景

- CAD/PDM/PLM/BIM開発を用途として掲げています。

## 依存関係

- condaパッケージはconda-forgeで提供される第三者ライブラリに依存するとREADMEに記載されています。

## 実行条件

- README記載のcondaパッケージ対象はPython 3.10〜3.14、win32・win64・linux64・osx64です。記載の導入例はPython 3.12とpythonocc-core 8.0.1.2を指定しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `conda create --name=pyoccenv python=3.12`、`conda activate pyoccenv`、`conda install -c conda-forge pythonocc-core=8.0.1.2`。

## 変更履歴

- 2026-12-26: 初回登録
