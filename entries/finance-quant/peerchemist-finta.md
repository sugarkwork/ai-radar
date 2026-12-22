---
name: "FinTA (Financial Technical Analysis)"
genre: "finance-quant"
url: "https://github.com/peerchemist/finta"
repo: "peerchemist/finta"
license: "LGPL-3.0"
stars: 2264
language: "Python"
created: "2016-09-01"
updated: "2022-07-24"
forks: 715
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 764
archived: true
flags: ["unverified"]
risk_notes: "READMEは作業中でバグが予想され、一部の指標結果が正確でない可能性があると説明しています。README上ではPython 3.6+、pandas 1.0.0+ですが、現行環境での実行互換性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:42:19.710365+00:00"
---

# FinTA (Financial Technical Analysis)

## 出来ること

- 公式READMEによると、Pandas上で80種類以上の金融テクニカル指標を計算できます。移動平均、MACD、RSI、ボリンジャーバンド、出来高系指標などを列挙しています。READMEは、一部指標の結果が正確でない可能性があると注意しています。

## 目的・背景

- 金融テクニカル分析の一般的な指標をPandasで利用するためのライブラリです。売買判断や利益を保証するものではありません。

## 依存関係

- README記載: Python 3.6+、pandas 1.0.0+。

## 実行条件

- 入力には小文字の `open`, `high`, `low`, `close` 列を持つOHLC DataFrameが必要です。OHLCV入力を要求する指標では `volume` 列も必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install finta` でインストールし、`from finta import TA` で読み込みます。OHLC DataFrameを用意して、例として `TA.SMA(ohlc, 42)` のように指標を呼び出します。CSVの場合はREADMEの例にあるように `pd.read_csv(..., index_col="date", parse_dates=True)` で読み込みます。

## 変更履歴

- 2026-12-22: 初回登録
