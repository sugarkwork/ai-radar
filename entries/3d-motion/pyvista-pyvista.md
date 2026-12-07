---
name: "PyVista"
genre: "3d-motion"
url: "https://github.com/pyvista/pyvista"
repo: "pyvista/pyvista"
license: "MIT"
stars: 3902
language: "Python"
created: "2017-05-31"
updated: "2026-12-05"
forks: 687
open_issues: 529
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 377797
archived: false
flags: ["unverified"]
risk_notes: "投稿者は鎧を部品化する用途を述べているが、READMEではその用途向けの手順や効果を確認できない。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:39:25.131823+00:00"
---

# PyVista

## 出来ること

- 公式READMEでは、NumPyを使った3D可視化・メッシュ解析、点群・表面・体積メッシュ向けのデータ構造とフィルター、統一されたプロット機能を提供すると説明されている。フィルターには clipping や slicing などが含まれる。投稿者は平面や箱でメッシュをスライスして鎧を部品化する用途を挙げているが、その具体的な用途向け手順はREADMEで確認できない。

## 目的・背景

- 科学・工学分野の3Dデータの可視化とメッシュ解析を行うPythonライブラリとして紹介されている。

## 依存関係

- READMEではNumPy-native APIと、基盤となるVTKが記載されている。

## 実行条件

- README記載の対応Pythonは3.10以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は `pip install pyvista`。conda-forgeを使う場合は `conda install -c conda-forge pyvista`。

## 変更履歴

- 2026-12-07: 初回登録
