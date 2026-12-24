---
name: "FinanceToolkit"
genre: "finance-quant"
url: "https://github.com/JerBouma/FinanceToolkit"
repo: "JerBouma/FinanceToolkit"
license: "MIT"
stars: 5664
language: "Python"
created: "2019-04-08"
updated: "2026-12-23"
forks: 674
open_issues: 3
commits_30d: 26
commit_cadence: "daily"
commits_90d: 100
size_kb: 359336
archived: false
flags: ["unverified"]
risk_notes: "データの正確性は保証されていないと作者が記載。FinancialModelingPrepの無料プランは1日250リクエスト、5年分のデータ、米国取引所上場企業に制限される。READMEは予測精度や投資成果を示すものではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:22:44.497993+00:00"
---

# FinanceToolkit

## 出来ること

- 財務諸表などのデータを取得し、財務指標やパフォーマンス・リスク指標を計算するPythonツールキット。READMEでは株式、オプション、通貨、暗号資産、ETF、投資信託、指数、マネーマーケット、コモディティ、経済指標などを対象として挙げている。売買や利益を保証するものではない。

## 目的・背景

- 作者は、提供元によって同じ金融指標の計算結果が異なり、算出方法が見えにくい問題を背景として説明している。READMEによると、計算方法を明示した金融メソッドを提供し、利用者が計算内容を確認できるようにすることを目的としている。

## 依存関係

- Pythonパッケージとしてpipでインストールする。財務データ取得にはFinancialModelingPrepのAPIキーが必要。データソースは既定でFinancialModelingPrepを優先し、取得に失敗した場合はYahoo Financeへ切り替える設定がある。

## 実行条件

- FinancialModelingPrepの無料プランは1日250リクエスト、5年分のデータ、米国取引所上場企業に制限されるとREADMEに記載。FinancialModelingPrepのみ、またはYahoo Financeのみを使う設定も可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install financetoolkit -U` でインストール。2. FinancialModelingPrepのAPIキーを取得。3. `from financetoolkit import Toolkit` を読み込み、`Toolkit(tickers=['AAPL', 'MSFT'], api_key='取得したAPIキー')` のように初期化する。

## 変更履歴

- 2026-12-24: 初回登録
