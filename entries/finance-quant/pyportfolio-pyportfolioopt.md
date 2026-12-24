---
name: "PyPortfolioOpt"
genre: "finance-quant"
url: "https://github.com/PyPortfolio/PyPortfolioOpt"
repo: "PyPortfolio/PyPortfolioOpt"
license: "MIT"
stars: 6258
language: "Jupyter Notebook"
created: "2018-05-29"
updated: "2026-07-07"
forks: 1216
open_issues: 137
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15197
archived: false
flags: ["unverified"]
risk_notes: "READMEの例は過去データに基づく最適化例で、将来の成績や投資成果を示すものではない。README自身も投資助言ではないと明記している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:22:21.574703+00:00"
---

# PyPortfolioOpt

## 出来ること

- 平均分散最適化、Black-Litterman配分、共分散の縮小推定、Hierarchical Risk Parityなどのポートフォリオ最適化機能を提供する。期待リターン・リスク推定、目的関数、最適化器を組み合わせられる。

## 目的・背景

- READMEでは、期待リターンと資産間のリスク推定を使ってポートフォリオ配分を最適化するためのライブラリと説明している。過去データから推定した値を使う場合、真の将来値が既知であるという理論上の保証は得られないとも説明している。

## 依存関係

- READMEに依存パッケージの一覧は記載されていない。

## 実行条件

- READMEにはpipでのインストール手順とPythonコード例がある。対応Python版などの詳細条件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pyportfolioopt`で導入する。価格データをpandas DataFrameとして読み込み、`expected_returns.mean_historical_return`と`risk_models.sample_cov`で推定値を作成し、`EfficientFrontier(mu, S)`から`max_sharpe()`を呼び出してウェイトを得る。README例では`clean_weights()`で整理し、`portfolio_performance()`で期待年率リターン・年率ボラティリティ・Sharpe比を表示する。

## 変更履歴

- 2026-12-24: 初回登録
