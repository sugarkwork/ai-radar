---
name: "AlphaPurify"
genre: "finance-quant"
url: "https://github.com/eliasswu/AlphaPurify"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の対象説明はTradingViewのPine Script指標6種だが、指定リポジトリのREADMEはAlphaPurifyを因子研究用Pythonライブラリと説明する。 元投稿はtiprolinのTradingView/Pine Script指標6種を紹介しているが、指定リポジトリのREADMEはElias WuのPythonライブラリを説明している。元投稿の指標との対応は確認できない。高速性の記載は作者の主張であり、独立実測条件の詳細は不明。"
repo: "eliasswu/AlphaPurify"
stars: 656
forks: 109
open_issues: 6
size_kb: 10271
language: "Python"
created: "2026-02-26"
updated: "2026-11-30"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2133440313394135395"]
fetched_at: "2026-12-25T06:42:55.096103+00:00"
---

# AlphaPurify

## 出来ること

- 因子の外れ値処理・中立化・標準化、IC/Rank IC分析、ロング・ショート・ロングショートの分位別バックテスト、因子別の収益寄与分析を行う。READMEでは手数料、スリッページ、リバランス、ウェイト変動のモデル化とPlotlyによる可視化を説明している。

## 目的・背景

- 定量投資の因子構築から前処理、バックテスト、収益帰属までを一つのPythonライブラリで扱う。実取引の発注機能はREADMEでは確認できない。

## 依存関係

- READMEはPlotlyによる対話型可視化を記載。依存パッケージの完全な一覧やバージョン制約は添付READMEでは不明。

## 実行条件

- READMEのバッジはPython 3.10以上、Linux・Windows・macOSを示す。入力DataFrameには時刻、資産識別子、価格、因子の列が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install alphapurify` で安定版を導入する。DataFrameを用意し、`AlphaPurifier(df, factor_col="alpha_003").winsorize(method="mad").standardize(method="zscore").to_result()` で前処理する。`FactorAnalyzer` に列名を指定して `run()` を実行し、`create_long_return_sheet()` や `create_single_fac_ic_sheet()` でレポートを作成する。

## 変更履歴

- 2026-12-25: 初回登録
