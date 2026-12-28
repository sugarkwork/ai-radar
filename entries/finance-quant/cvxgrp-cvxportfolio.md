---
name: "Cvxportfolio"
genre: "finance-quant"
url: "https://github.com/cvxgrp/cvxportfolio"
repo: "cvxgrp/cvxportfolio"
license: "GPL-3.0"
stars: 1351
language: "Python"
created: "2017-01-11"
updated: "2026-04-27"
forks: 311
open_issues: 37
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 325933
archived: false
flags: ["unverified"]
risk_notes: "READMEはバックテストのシミュレーションを説明しており、実取引の発注機能や将来の利益を裏付けるものではない。実績の主張はバックテスト期間・手数料・検証条件を含めて確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Naiivy9/status/2137532770268188879"]
fetched_at: "2026-12-28T14:12:34.172232+00:00"
---

# Cvxportfolio

## 出来ること

- ポートフォリオ最適化とバックテストを行うPythonライブラリ。READMEの例では、リターン予測、共分散、リスク予測誤差、株式取引コストを組み合わせた目的関数とレバレッジ制約を設定し、複数期間最適化ポリシーを米国株式シミュレーターでバックテストする。READMEは、各時点のポリシーが過去データだけを使い、保有コストと取引コストを既定で含むと説明している。

## 目的・背景

- ポートフォリオ最適化モデルとバックテストを実装し、README記載の付属論文のモデルを提供する。

## 依存関係

- READMEに記載された主な依存関係は、数値ソルバーとの接続に使うCVXPYと、データベースとの接続に使うPandas。

## 実行条件

- Python環境で`pip install -U cvxportfolio`によりインストールできる。Anacondaからのインストールにも対応するとREADMEに記載。READMEはPython 3.8〜3.12と、主要依存関係の近年の版をテスト対象として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```python
import cvxportfolio as cvx

gamma = 3
kappa = 0.05
objective = cvx.ReturnsForecast() - gamma * (
    cvx.FullCovariance() + kappa * cvx.RiskForecastError()
) - cvx.StocksTransactionCost()
constraints = [cvx.LeverageLimit(3)]
policy = cvx.MultiPeriodOptimization(objective, constraints, planning_horizon=2)
simulator = cvx.StockMarketSimulator(['AAPL', 'AMZN', 'TSLA', 'GM', 'CVX', 'NKE'])
result = simulator.backtest(policy, start_time='2020-01-01')
print(result)
result.plot()
```
READMEの例では市場データを公開ソース（Yahoo Finance）から取得し、予測をバックテスト中に過去データから逐次計算する。

## 変更履歴

- 2026-12-28: 初回登録
