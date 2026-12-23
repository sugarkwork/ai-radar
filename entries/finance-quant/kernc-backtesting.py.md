---
name: "Backtesting.py"
genre: "finance-quant"
url: "https://github.com/kernc/backtesting.py"
flags: ["unverified"]
risk_notes: "掲載結果は作者の作例。将来の収益を保証しない。具体的な依存パッケージと対応OS・Pythonバージョンは添付READMEでは不明。"
repo: "kernc/backtesting.py"
stars: 9464
forks: 1629
open_issues: 128
size_kb: 17483
language: "Python"
created: "2019-01-02"
updated: "2026-08-05"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135603809040969994"]
fetched_at: "2026-12-23T11:09:21.038555+00:00"
---

# Backtesting.py

## 出来ること

- OHLC(V)データを使った売買戦略のバックテスト、戦略パラメータの最適化、取引結果の集計、対話型グラフの表示ができる。

## 目的・背景

- Pythonで売買戦略を実装し、過去データに対する挙動を評価するためのライブラリ。実取引の収益性はバックテスト結果だけでは判断できない。

## 依存関係

- READMEは指標ライブラリを任意に選べると説明している。最適化にはSAMBOを利用する。必須依存パッケージの全一覧はREADMEに記載されていない。

## 実行条件

- Pythonとパッケージを使用する。作例では付属のGOOGデータを使う。独自の検証にはOHLC(V)形式の価格データが必要。対応OSとPythonの最低バージョンはREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install backtesting` で導入する。READMEの例に従い、`Strategy` を継承して `init()` で10期間と20期間のSMAを定義し、`next()` で交差時の売買を指定する。`Backtest(GOOG, SmaCross, commission=.002, exclusive_orders=True)` を作成し、`bt.run()` で集計、`bt.plot()` で可視化する。

## 変更履歴

- 2026-12-23: 初回登録
