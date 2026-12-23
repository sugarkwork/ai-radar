---
name: "FibAlgo Free TradingView Indicators"
genre: "finance-quant"
url: "https://github.com/FibAlgo/free-tradingview-indicators"
repo: "FibAlgo/free-tradingview-indicators"
stars: 9
forks: 1
open_issues: 0
size_kb: 79
language: "unknown"
created: "2026-12-20"
updated: "2026-12-22"
archived: false
license: "MPL-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135691640677466431"]
fetched_at: "2026-12-23T18:29:37.076207+00:00"
---

# FibAlgo Free TradingView Indicators

## 出来ること

- Pine Script v6のインジケーター8個とライブラリ1個を提供します。READMEでは、Wyckoffの売買テストの採点、確定したスイングに基づくフィボナッチ水準、前日・前週高安の結果記録、ICTセッションの高安スイープ集計、イベント後の値動きと全バー基準値の比較などを説明しています。イベント統計は記述的な履歴集計で、シグナルや予測ではありません。Risk & Reward Guardrailは仮想的な損失予算とポジションサイズ計算を行い、売買シグナルは出しません。

## 目的・背景

- READMEは本リポジトリを教育用ツールと説明し、金融助言ではないとしています。複数のスクリプトは確定足のみで計算し、個別の挙動は各スクリプトのヘッダーとTradingView上の説明を確認するよう案内しています。

## 依存関係

- READMEに記載された利用先はTradingViewのPine Editorです。リポジトリ内の`.pine`ファイルをエディターへコピーしてチャートに追加する方法、またはTradingView上の各スクリプトをチャートに追加する方法が記載されています。

## 実行条件

- Pine Script v6。ICT Session Killzones & Sweep Outcome Recordは1時間足以下が必要とREADMEに記載されています。その他の個別条件は各スクリプトのヘッダーとTradingView上の説明を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) 表のTradingViewリンクを開いてチャートに追加する、または 2) 対象の`.pine`ファイルを開いて内容をTradingView Pine Editorへコピーし、**Add to chart**をクリックします。

## 変更履歴

- 2026-12-23: 初回登録
