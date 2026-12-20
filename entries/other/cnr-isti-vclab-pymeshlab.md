---
name: "PyMeshLab"
genre: "other"
url: "https://github.com/cnr-isti-vclab/PyMeshLab"
repo: "cnr-isti-vclab/PyMeshLab"
license: "GPL-3.0"
language: "C++"
stars: 1009
forks: 86
open_issues: 79
size_kb: 255155
created: "2020-07-03"
updated: "2026-02-03"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:25:34.087169+00:00"
---

# PyMeshLab

## 出来ること

- 公式READMEによると、PyMeshLabはPythonからMeshLabのフィルターを利用し、3D三角形メッシュを処理できる。READMEにはメッシュの読み込み、凸包フィルターの適用、保存の例がある。投稿にある「多数の部品を一体化する」効果はREADMEで確認できない。

## 目的・背景

- MeshLabをPythonから操作するライブラリとしてREADMEで説明されている。

## 依存関係

- READMEはPythonバインディングがpybind11で生成されると説明している。

## 実行条件

- READMEにはpipまたはConda-Forgeを使ったインストール例と、Pythonでの利用例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pip3 install pymeshlab` の後、Pythonで `import pymeshlab`、`ms = pymeshlab.MeshSet()` を実行する。続けて `ms.load_new_mesh('airplane.obj')`、`ms.generate_convex_hull()`、`ms.save_current_mesh('convex_hull.ply')` で読み込み・フィルター適用・保存を行う。

## 変更履歴

- 2026-12-20: 初回登録
