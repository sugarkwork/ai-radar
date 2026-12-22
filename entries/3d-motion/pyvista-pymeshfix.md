---
name: "PyMeshFix"
genre: "3d-motion"
url: "https://github.com/pyvista/pymeshfix"
repo: "pyvista/pymeshfix"
license: "GPL-3.0"
stars: 419
language: "C++"
created: "2016-09-20"
updated: "2026-11-01"
forks: 36
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 63436
archived: false
flags: ["unverified"]
risk_notes: "入力は単一の閉じた立体を表すことが想定されています。READMEは、典型的なデジタイズ済みメッシュの欠陥向けで、CADなど別種のメッシュでは失敗または粗い結果になる可能性があると説明しています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135425131769979262"]
fetched_at: "2026-12-22T23:04:03.159527+00:00"
---

# PyMeshFix

## 出来ること

- PyMeshFixは、MeshFix v2.1を基にしたPython/Cythonラッパーです。ポリゴンメッシュの特定の欠陥を修正し、入力のコピーを生成します。READMEでは、単一の閉じた立体を入力とし、穴のない三角形メッシュを出力すると説明しています。

## 目的・背景

- 生のデジタイズ済みメッシュに典型的な欠陥を修復するためのライブラリです。READMEによると、欠陥のない表面領域は変更されず、特異点、自己交差、退化要素が除去されます。

## 依存関係

- READMEにはnumpyが必須、pyvistaは任意とあります。pyvistaを導入すると、PyMeshFixから直接プロットできます。

## 実行条件

- 入力メッシュは単一の閉じた立体を表すことが想定されています。READMEは、CADのテッセレーションなど他種の入力では失敗または粗い結果になる可能性を挙げています。MeshFixを商用ソフトウェアの一部として使う場合は、著者およびIMATI-GE/CNRとの適切なライセンス契約が必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pymeshfix`でインストールできます。ファイルを処理する例は、Pythonで`import pymeshfix`の後に`pymeshfix.clean_from_file(infile, outfile)`を呼び出します。頂点・面配列を使う場合は`pymeshfix.clean_from_arrays(v, f)`で修復済み配列を取得できます。

## 変更履歴

- 2026-12-22: 初回登録
