---
name: "pypbo"
genre: "finance-quant"
url: "https://github.com/esvhd/pypbo"
repo: "esvhd/pypbo"
license: "AGPL-3.0"
stars: 147
language: "Python"
created: "2016-08-28"
updated: "2026-07-06"
forks: 49
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 88
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:27:09.369886+00:00"
---

# pypbo

## 出来ること

- READMEでは、バックテストの過剰適合確率、アウト・オブ・サンプル成績が閾値を下回る確率、パフォーマンス劣化、確率的優越性、Probabilistic Sharpe Ratio、Minimum Track Record Length、Minimum Backtest Length、Deflated Sharpe Ratioの統計量を挙げている。これらはREADMEに記載された機能であり、実市場での予測精度や利益を示すものではない。

## 目的・背景

- バックテストの過剰適合確率（Probability of Backtest Overfitting）をPythonで扱う実装として説明されている。READMEは関連する研究論文を参考文献に挙げている。

## 依存関係

- README記載の必須パッケージはjoblib、seaborn、statsmodels 0.8.0。

## 実行条件

- Pythonで利用する例がREADMEに掲載されている。例ではpypboとpypbo.perfをimportし、pbo.pbo(...)を呼び出す。README記載の例以外の環境条件や現在の依存パッケージとの互換性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、pypboとpypbo.perfをimportし、収益データフレームrtns_df、指標関数metric、分割数Sなどを用意してpbo.pbo(rtns_df, S=S, metric_func=metric, threshold=1, n_jobs=4, plot=True, verbose=False, hist=False)を呼び出す。READMEでは実行例が示されているが、この環境での実行・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録
