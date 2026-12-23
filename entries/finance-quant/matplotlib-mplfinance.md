---
name: "mplfinance"
genre: "finance-quant"
url: "https://github.com/matplotlib/mplfinance"
repo: "matplotlib/mplfinance"
license: "unknown"
stars: 4487
language: "Python"
created: "2019-12-05"
updated: "2024-08-08"
forks: 682
open_issues: 181
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 87332
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/danikkk_wqs/status/2135169717669101690"]
fetched_at: "2026-12-23T04:01:18.043684+00:00"
---

# mplfinance

## 出来ること

- Pandas DataFrame形式の金融データをプロットできる。READMEにはOHLC、ローソク足、ライン、Renko、Point and Figureの表示例のほか、移動平均と出来高の表示例がある。

## 目的・背景

- matplotlibを使った金融データの可視化・視覚分析用ユーティリティ。READMEでは新APIがPandas DataFrameと連携し、旧APIで手動だったmatplotlibの追加作業を自動化すると説明している。

## 依存関係

- READMEによるとmatplotlibとpandasが必要。

## 実行条件

- READMEの基本例は、Open、High、Low、Close列とPandas DatetimeIndexを持つDataFrameを入力にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install --upgrade mplfinance` でインストールし、OHLCデータを含むPandas DataFrameを用意する。`import mplfinance as mpf` の後、`mpf.plot(data)` を呼び出して表示する。ローソク足にする場合は `mpf.plot(data, type='candle')`、移動平均や出来高は `mav` や `volume=True` を指定する。

## 変更履歴

- 2026-12-23: 初回登録
