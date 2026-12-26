---
name: "quant-formulas-trading"
genre: "finance-quant"
url: "https://github.com/DipperPol/quant-formulas-trading"
repo: "DipperPol/quant-formulas-trading"
license: "MIT"
stars: 207
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
forks: 50
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 932
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はTradingView用Pine Script v6のボラティリティ指標と偽ブレイク検出を説明するが、対象リポジトリのREADMEはNumPy・SciPyを使うPython数式集と8分野の関数を説明している。投稿記載のTradingView指標としての機能はこのREADMEで確認できない。 元投稿はTradingView向けPine Script v6の指標を説明しているが、確認したリポジトリREADMEはNumPy・SciPyを使うPython数式ライブラリを説明しており、投稿の機能説明とは一致しない。TradingView指標として扱わない。売買戦略の実運用成績やバックテスト結果はREADMEから確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132715582143472051"]
fetched_at: "2026-12-26T10:44:43.761285+00:00"
---

# quant-formulas-trading

## 出来ること

- READMEでは、ポジション sizing、オプション評価、リスク指標、ボラティリティ推定、マーケットメイク、注文執行、統計的裁定、ポートフォリオ構築の数式とPython関数を紹介している。例としてKelly基準、Black–Scholes–Merton、Sharpe ratio、GARCH(1,1)、Avellaneda–Stoikov、Almgren–Chriss、ヘッジ比率推定、risk parityなどを掲載。

## 目的・背景

- READMEは、トレーディング業務の各分野で使われる数式を一か所にまとめ、出典・説明・読みやすいPython関数・テストを添える目的を説明している。READMEの記載に基づく紹介であり、各手法の実運用上の有効性や収益性を独立に確認したものではない。

## 依存関係

- READMEには依存関係としてNumPyとSciPyが記載されている。

## 実行条件

- READMEはPython関数の利用例を示し、Claude Code向けプラグイン導入手順にはClaude Code 2.1.275以降という条件を記載している。Pythonの必要バージョンや他の実行環境の詳細は、確認したREADME本文からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Pythonから `from quantdesk import sizing` を実行し、`sizing.kelly_binary(p=0.6, b=1)` のように関数を呼び出す。READMEはClaude Code向けに `/plugin install quant-formulas-trading --marketplace DipperPol/quant-formulas-trading` という導入コマンドも案内している。

## 変更履歴

- 2026-12-26: 初回登録
