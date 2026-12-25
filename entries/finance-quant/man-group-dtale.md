---
name: "D-Tale"
genre: "finance-quant"
url: "https://github.com/man-group/dtale"
flags: ["unverified"]
risk_notes: "売買戦略の予測精度、バックテスト、実取引機能は添付READMEで確認できない。日本語対応は不明。"
repo: "man-group/dtale"
stars: 5304
forks: 456
open_issues: 50
size_kb: 133132
language: "TypeScript"
created: "2019-07-15"
updated: "2026-12-15"
archived: false
license: "LGPL-2.1"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:32:10.527643+00:00"
---

# D-Tale

## 出来ること

- PandasのDataFrame、Series、MultiIndex、DatetimeIndex、RangeIndexをブラウザで閲覧・分析できる。READMEには相関、欠損値分析、外れ値検出、フィルタ、グラフ、CSV出力などの項目がある。

## 目的・背景

- Pandasのデータ探索をWeb画面から行うためのツール。FlaskのバックエンドとReactのフロントエンドで構成され、Python/IPython端末やノートブックとの連携をREADMEが説明している。

## 依存関係

- READMEはPandas、Flask、Reactを構成要素として挙げている。Pythonパッケージとしてpipまたはcondaから導入できる。グラフのPNG出力用にはpython-kaleidoの追加インストール手順がある。

## 実行条件

- READMEはPython端末、Jupyter Notebook、Docker、Google Colabなどでの利用項目を掲載している。添付範囲ではPythonの対応バージョンやOSの具体的な制約は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、Python環境で `pip install dtale` を実行する。condaを使う場合は `conda install dtale -c conda-forge`。利用方法は公式READMEのGetting Startedを参照する。

## 変更履歴

- 2026-12-25: 初回登録
