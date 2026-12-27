---
name: "bt"
genre: "finance-quant"
url: "https://github.com/pmorissette/bt"
flags: ["unverified"]
risk_notes: "READMEの例は合成価格データを使う。実データでの結果や投稿にある各種分析機能の主張は、このREADMEだけでは確認できない。バックテスト結果は将来の成績を予測しないとREADMEに記載されている。"
repo: "pmorissette/bt"
stars: 3075
forks: 538
open_issues: 14
size_kb: 24493
language: "Python"
created: "2014-06-19"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:43:14.074759+00:00"
---

# bt

## 出来ること

- 再利用可能なPythonコンポーネントで投資戦略を構成し、価格データを使ったバックテストを実行できる。戦略のスケジュール、銘柄選択、ウェイト設定、リバランスを組み合わせ、ポジション、取引、リターン、ドローダウンなどを確認・比較できる。手数料や取引コストのモデルも設定できる。これらは公式READMEの説明であり、将来の運用成績を示すものではない。

## 目的・背景

- 投資戦略を再利用可能なPythonコンポーネントから作成し、テスト・比較するためのライブラリ。

## 依存関係

- READMEの例ではNumPy、pandas、btをimportしている。btの追加依存関係の詳細はREADME本文に列挙されていない。

## 実行条件

- READMEには `pip install bt` によるインストール例がある。最初のバックテスト例は合成価格データを使うため、市場データのダウンロードなしで実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install bt` でインストールする。
2. NumPyとpandasで価格データのDataFrameを用意する。READMEの例は2資産分の合成価格を252営業日分作る。
3. `bt.Strategy` に `RunMonthly()`、`SelectAll()`、`WeighEqually()`、`Rebalance()` を指定する。
4. `bt.run(bt.Backtest(strategy, prices))` を実行し、結果に `display()` を呼び出す。

READMEの例では両資産を選び、均等配分で毎月リバランスする。実データに置き換える場合、データ品質とモデル化の前提が結果に影響する。

## 変更履歴

- 2026-12-27: 初回登録
