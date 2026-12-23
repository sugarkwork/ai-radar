---
name: "Empyrical Reloaded"
genre: "finance-quant"
url: "https://github.com/stefan-jansen/empyrical-reloaded"
repo: "stefan-jansen/empyrical-reloaded"
license: "Apache-2.0"
stars: 140
language: "Python"
created: "2021-02-23"
updated: "2026-12-22"
forks: 58
open_issues: 5
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 100
size_kb: 3292
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:27:05.527189+00:00"
---

# Empyrical Reloaded

## 出来ること

- リターンやボラティリティ、alpha・beta、Value at Risk、Sharpe・Sortino比、最大ドローダウンなどの金融リターン・リスク指標を計算できます。ローリング指標にも対応し、NumPy配列とPandasデータ構造を利用できます。これらはREADMEが説明する機能であり、予測性能や投資成果を示すものではありません。

## 目的・背景

- READMEは、Empyrical Reloadedを金融リターンとリスク指標のPythonライブラリと説明しています。保守はバグ・セキュリティ・互換性修正を継続し、新機能開発はML4T Diagnosticに注力すると記載しています。

## 依存関係

- READMEによると、インストーラーがNumPy、pandas、SciPyなどの宣言済み実行時依存関係を提供します。Yahoo Financeから価格データを取得する例には任意依存のyfinance、Fama-Frenchリスクファクター取得には任意依存のpandas-datareaderが必要です。描画例のseabornとmatplotlibは別途インストールが必要です。

## 実行条件

- READMEではPython 3.11〜3.15をサポート対象とし、Python 3.9・3.10は現行リリースでサポート終了としています。pipまたはconda-forgeからインストールできます。NumPy 2.0以降を使う場合、pandas 2.2.2以降が必要との注意があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install empyrical-reloaded`でインストールします。READMEの例では、`import numpy as np`と`from empyrical import max_drawdown, alpha_beta`を使い、リターン配列を用意して`max_drawdown(returns)`および`alpha_beta(returns, benchmark_returns)`を呼び出します。

## 変更履歴

- 2026-12-23: 初回登録
