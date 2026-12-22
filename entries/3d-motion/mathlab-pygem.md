---
name: "PyGeM"
genre: "3d-motion"
url: "https://github.com/mathLab/PyGeM"
repo: "mathLab/PyGeM"
stars: 426
forks: 126
open_issues: 3
size_kb: 31142
language: "Python"
created: "2016-03-14"
updated: "2026-06-26"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135231033612140760"]
fetched_at: "2026-12-22T13:20:15.607610+00:00"
---

# PyGeM

## 出来ること

- FFD、RBF、IDWを用いて既存の形状やメッシュを変形する。READMEではIGES、STEP、STL、UNV、Elmer、OpenFOAM、VTK、LS-Dynaの形式を挙げている。地形への適用は投稿者の提案であり、専用の地形生成機能はREADMEで確認できない。

## 目的・背景

- 複雑な形状をパラメータ化し、設計変更を扱うためのPythonパッケージ。作者は船体や自動車部品の変形例を掲載している。

## 依存関係

- numpy、scipy、matplotlib。文書生成にはsphinx、テストにはpytest。IGESを扱うCADサブモジュールにはpythonocc-coreが必要で、READMEはconda-forgeからの導入を案内している。

## 実行条件

- READMEではPython 3.9以上でテスト済みと説明している。Python 2は保守対象外。Dockerイメージによる実行方法も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得してディレクトリに移動し、インストールする。

```bash
git clone https://github.com/mathLab/PyGeM
cd PyGeM
pip install .
```

テストにはpytestを導入して `pytest` を実行する。変形の利用例は `tutorials/README.md` を参照する。

## 変更履歴

- 2026-12-22: 初回登録
