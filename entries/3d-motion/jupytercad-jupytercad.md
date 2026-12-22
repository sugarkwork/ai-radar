---
name: "JupyterCAD"
genre: "3d-motion"
url: "https://github.com/jupytercad/JupyterCAD"
repo: "jupytercad/JupyterCAD"
stars: 241
forks: 26
open_issues: 72
size_kb: 62724
language: "TypeScript"
created: "2021-11-24"
updated: "2026-12-22"
archived: false
license: "BSD-3-Clause"
commits_30d: 2
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135240753186218235"]
fetched_at: "2026-12-22T13:30:07.645775+00:00"
---

# JupyterCAD

## 出来ること

- JupyterLabで3D形状を作成・操作できる。プリミティブ、変換、Boolean演算に対応。READMEによると同じファイルを複数人で編集でき、FreeCADモデルの入出力にも対応する。JupyterLiteの静的配信では共同編集は未対応。

## 目的・背景

- JupyterLab内で3D形状を作成し、複数人で形状について議論・編集するための拡張。

## 依存関係

- READMEの要件はJupyterLab 4.0.0以上。FreeCADは任意。conda/mamba経由ではFreeCADが自動導入される。FCStdファイルの編集には追加パッケージ `jupytercad-freecad` を案内している。

## 実行条件

- JupyterLab上で利用可能。JupyterLiteでは `jupytercad-lite` を使い、サーバーなしのブラウザー環境に配置できる。OSの対応範囲は添付READMEでは不明。ライセンスはBSD-3-Clause。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JupyterLab 4.0.0以上の環境で `pip install jupytercad` を実行する。または `mamba install -c conda-forge jupytercad` を使う。導入後、JupyterLabでCADビューアーを開き、3D形状を作成する。

## 変更履歴

- 2026-12-22: 初回登録
