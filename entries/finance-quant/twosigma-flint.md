---
name: "Flint"
genre: "finance-quant"
url: "https://github.com/twosigma/flint"
repo: "twosigma/flint"
license: "Apache-2.0"
stars: 1224
language: "Scala"
created: "2016-10-19"
updated: "2020-07-03"
forks: 201
open_issues: 44
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1503
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された要件はSpark 2.3/2.4、Scala 2.12、Python 3.5以上。リポジトリの最終更新日は2020-07-03で、現在の環境での互換性と実用性は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:05.436317+00:00"
---

# Flint

## 出来ること

- Apache Spark上で、時系列データを表すTimeSeriesRDD（PythonではTimeSeriesDataFrame）を使った分析・操作を行う。READMEでは、同一時刻や時刻区間でのグループ化、ウィンドウ追加、時間許容幅を指定した時系列結合、周期単位の集計などを紹介している。市場価格の予測や売買機能はREADMEから確認できない。

## 目的・背景

- 金融やIoTのSparkアプリケーションで大規模な時系列分析を行うためのライブラリとして説明されている。時系列データの順序性を利用し、パネルデータや大規模な高頻度データを効率的に処理することを目指す、とREADMEに記載されている。

## 依存関係

- README記載の要件はSpark 2.3または2.4、Scala 2.12、Python 3.5以上。PySparkで使う場合はScala artifactとPython artifactの両方が必要とされている。

## 実行条件

- READMEには、Scala artifactはMaven Central、Python artifactはPyPIで公開とある。ソースからのビルド例として、トップディレクトリで `sbt assemblyNoTest`、Pythonサブディレクトリで `python setup.py install` または `pip install .` を示している。Python bindingsの手順は `python/README.md` を参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのScala例では、`CSV.from(sqlContext, "file://foo/bar/data.csv", header = true, dateFormat = "yyyyMMdd HH:mm:ss.SSS", codec = "gzip", sorted = true)` で、ヘッダーと日時形式を指定したgzip CSVからTimeSeriesRDDを作成する。DataFrameから作る場合は、`time` というLongType列を用意し、時刻順にソートした上で `TimeSeriesRDD.fromDF(dataFrame = df)(isSorted = true, timeUnit = MILLISECONDS)` を呼ぶ。

## 変更履歴

- 2026-12-23: 初回登録
