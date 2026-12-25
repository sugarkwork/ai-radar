---
name: "sdf"
genre: "3d-motion"
url: "https://github.com/fogleman/sdf"
repo: "fogleman/sdf"
stars: 2034
forks: 175
open_issues: 36
size_kb: 8443
language: "Python"
created: "2021-01-19"
updated: "2026-09-30"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2133493576717959575"]
fetched_at: "2026-12-25T05:35:00.072314+00:00"
---

# sdf

## 出来ること

- 球や箱などのSDFを和・積・差で組み合わせ、Marching Cubesでメッシュ化する。バイナリSTLを直接出力し、meshio経由でOBJ、PLY、VTKなどにも対応する。境界、解像度、バッチサイズ、ワーカースレッド数を指定できる。

## 目的・背景

- Pythonの簡潔なAPIで3D形状を記述し、3Dプリントや3Dアプリケーション向けのメッシュを生成する。NumPyによる一括評価と複数スレッドによるバッチ処理を利用する。

## 依存関係

- Python 3、matplotlib、meshio、NumPy、Pillow、scikit-image、SciPy。matplotlibは断面表示時のみ必要。メッシュをSDFとして使う場合はOpenVDBとそのPythonモジュールも必要。

## 実行条件

- READMEではvirtualenv内の開発用インストールを案内する。リポジトリ直下から実行する場合はインストールを省略できる。非一様スケーリングなどの不正確なSDFでは境界推定や疎なサンプリングに問題が生じる場合があり、boundsの指定やsparse=Falseが対処方法として示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/fogleman/sdf.git、cd sdf、virtualenv env、. env/bin/activate、pip install -e . を実行する。例の確認には python examples/example.py を使う。READMEではout.stlの生成を想定している。

## 変更履歴

- 2026-12-25: 初回登録
