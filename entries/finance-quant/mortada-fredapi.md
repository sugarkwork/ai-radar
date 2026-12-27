---
name: "fredapi"
genre: "finance-quant"
url: "https://github.com/mortada/fredapi"
repo: "mortada/fredapi"
license: "Apache-2.0"
stars: 1714
language: "Python"
created: "2014-08-22"
updated: "2026-01-28"
forks: 251
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 58
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:42:30.306438+00:00"
---

# fredapi

## 出来ること

- FREDのデータ系列を検索・取得し、pandasのSeriesまたはDataFrameとして扱うPython APIラッパー。ALFREDのデータ改訂について、初回リリース、最新値、指定日の時点で知られていた値、全リリース履歴やビンテージ日付を取得する例もREADMEに掲載されています。

## 目的・背景

- 経済データの改訂を踏まえ、「その時点で何が分かっていたか」を確認できるようにする用途がREADMEで説明されています。米国株の投資判断や将来のリターンを予測する機能は、確認したREADMEには記載されていません。

## 依存関係

- READMEに記載された依存関係はpandasです。

## 実行条件

- Python環境で `pip install fredapi` によりインストールします。利用にはFRED APIキーが必要で、環境変数 `FRED_API_KEY`、キーを保存したファイル、または `api_key` パラメータで設定する方法がREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、FRED APIキーを取得して設定し、`from fredapi import Fred` と `fred = Fred(api_key=...)` で初期化します。系列取得は `fred.get_series('SP500')` のように呼び出します。

## 変更履歴

- 2026-12-27: 初回登録
