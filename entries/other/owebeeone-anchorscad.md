---
name: "AnchorSCAD"
genre: "other"
url: "https://github.com/owebeeone/anchorscad"
repo: "owebeeone/anchorscad"
license: "LGPL-2.1"
stars: 80
language: "Python"
created: "2022-05-07"
updated: "2026-12-26"
forks: 2
open_issues: 2
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 4476
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2136852325851693100"]
fetched_at: "2026-12-26T18:38:09.224647+00:00"
---

# AnchorSCAD

## 出来ること

- Pythonでパラメトリックな3D形状を定義し、名前付きアンカーを使って部品を配置・組み立てる。STL、複数素材対応3MF、OpenSCADソースを生成できる。任意のデスクトップビューアーでは部品やアセンブリの確認、デザイン比較ができる。

## 目的・背景

- 形状の寸法を変更したとき、アンカーに取り付けた部品の位置関係を保つ設計を扱う。READMEでは、スリーブの高さを変更しても上部に取り付けたシールが追従する例を挙げている。

## 依存関係

- READMEの手順ではPython 3.12以降を使用し、`python -m pip install anchorscad`でインストールする。デスクトップビューアーには`anchorscad[desktop]`を指定し、グラフィカル環境とOpenGL 3.3が必要。コアAPIのみの場合は`anchorscad-core`を使用する。

## 実行条件

- PythonファイルをCLIまたはビューアーで開くコマンドは、対象モジュールとそのimportを実行する。READMEは信頼できるPythonファイルだけを開くよう注意している。STL・3MFファイルの閲覧にはPythonモデル実行は不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成・有効化し、`python -m pip install anchorscad`を実行する。READMEのspacer例のコードを`spacer.py`として保存し、`anchorscad --trust-python spacer.py`で形状一覧を確認する。デスクトップビューアーで開く場合は`anchorscad-desktop --trust-python spacer.py`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
