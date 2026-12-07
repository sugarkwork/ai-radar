---
name: "CadQuery"
genre: "other"
url: "https://github.com/CadQuery/cadquery"
repo: "CadQuery/cadquery"
license: "unknown"
stars: 6227
language: "Python"
created: "2018-10-28"
updated: "2026-12-04"
forks: 578
open_issues: 487
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 21
size_kb: 14751
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「モデルを切り分ける」「鎧の部品化」「リギング」やゲーム用戦士モデルへの適用は、添付READMEでは確認できない。READMEが説明するのはパラメトリックCADモデルの作成・出力であり、これらの機能やゲーム用途は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:39:37.342470+00:00"
---

# CadQuery

## 出来ること

- 公式READMEによると、CadQueryはPythonからパラメトリックな3D CADモデルを作成するライブラリ。STEP、DXF、STL、VRML、AMF、3MFなどへの出力、フィレットやロフトなどのモデリング、部品やアセンブリの構築に対応すると説明されている。

## 目的・背景

- GUIなしで使えるPythonライブラリとして設計され、サーバーへの統合や科学・工学向けスクリプトなどの用途が挙げられている。内部の可視化機能もある。

## 依存関係

- READMEでは依存関係にOCP（OpenCASCADE CADカーネルへのバインディング）を含むと説明している。conda系のインストール方法がよりよくサポートされているとしている。

## 実行条件

- README記載のpipインストールではPython 3.9〜3.12がサポート対象。OCPのバイナリwheelはLinux、macOS、Windows向けに配布されるが、Ubuntu 18.04など一部の古いLinux環境は非対応。conda/mamba/micromamba/pixiまたはpipで導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のconda手順は、`conda create -n cadquery`、`conda activate cadquery`、`mamba install -c conda-forge cadquery`。pipの場合は、仮想環境の利用を推奨し、`python3 -m pip install --upgrade pip`の後に`pip install cadquery`を実行する。

## 変更履歴

- 2026-12-07: 初回登録
