---
name: "numpy-stl"
genre: "other"
url: "https://github.com/wolph/numpy-stl"
repo: "wolph/numpy-stl"
license: "BSD-3-Clause"
stars: 690
language: "Python"
created: "2014-10-16"
updated: "2026-12-21"
forks: 123
open_issues: 7
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 79
size_kb: 4580
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133732446244114507"]
fetched_at: "2026-12-24T19:49:50.648151+00:00"
---

# numpy-stl

## 出来ること

- NumPyを使ってSTLを読み書き・変更するPythonライブラリです。READMEではバイナリ/ASCII STLの読み書き、PLYの読み書き、実験的な読み込み専用3MF、回転・平行移動・4×4行列変換、表面積・体積・重心・慣性テンソル・凸性の取得、メッシュ結合、形式変換CLIを案内しています。

## 目的・背景

- READMEは、NumPyのベクトル化配列演算を使う高速なメッシュ処理ライブラリと説明しています。速度の記載は作者提供のREADME内ベンチマークで、結果はハードウェアにより異なるとされています。

## 依存関係

- NumPy 1.24以上が必要で、通常のインストールで自動導入されます。ASCII STL処理向けのCython高速化は任意の `numpy-stl[fast]` で追加できます。

## 実行条件

- Python 3.10以上。README記載の対応プラットフォームはLinux、macOS、Windowsです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install numpy-stl` の後、`from stl import mesh` として `mesh.Mesh.from_file('model.stl')` で読み込み、`your_mesh.save('output.stl')` で保存します。ASCII/バイナリは読み込み時に自動判別するとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録
