---
name: "yahooquery"
genre: "finance-quant"
url: "https://github.com/dpguthrie/yahooquery"
repo: "dpguthrie/yahooquery"
license: "MIT"
stars: 934
language: "Python"
created: "2019-12-13"
updated: "2025-05-15"
forks: 163
open_issues: 87
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10084
archived: false
flags: ["unverified"]
risk_notes: "READMEはYahoo Financeの非公式APIを利用すると説明している。データの継続性・正確性や、投稿文にあるアナリスト予想・評価情報の取得範囲は、この資料だけでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:42:20.641180+00:00"
---

# yahooquery

## 出来ること

- READMEによると、Yahoo Financeの非公式APIエンドポイントから取得できるデータをPythonで扱うインターフェース。企業・銘柄データを取得でき、複数銘柄をまとめて指定する例も掲載されている。作者は非同期リクエストや、Yahoo Finance Premium購読者向けデータの取得にも触れている。

## 目的・背景

- Yahoo Financeの画面で見られるデータを、Pythonから取得・分析するためのライブラリ。README記載の取得例は株式データの参照で、売買判断や利益を保証するものではない。

## 依存関係

- README記載の依存関係はPandas、Requests、Requests-Futures。Premium購読者向け機能ではSeleniumを利用する。

## 実行条件

- READMEではPython 3.9以降が必要とされている（バージョン2.4.0以降）。通常の導入は `pip install yahooquery`。Premium購読者向け機能を使う場合は `pip install yahooquery[premium]` とし、Yahooへのログインが必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って `from yahooquery import Ticker`、`aapl = Ticker('aapl')` とし、`aapl.summary_detail` を参照する。複数銘柄は `Ticker(['fb', 'aapl', 'amzn', 'nflx', 'goog'])` のようにリストで指定できる。

## 変更履歴

- 2026-12-27: 初回登録
