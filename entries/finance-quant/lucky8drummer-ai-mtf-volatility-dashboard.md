---
name: "Multi-Timeframe Volatility Dashboard"
genre: "finance-quant"
url: "https://github.com/lucky8drummer-ai/mtf-volatility-dashboard"
repo: "lucky8drummer-ai/mtf-volatility-dashboard"
license: "MIT"
stars: 3
language: "unknown"
created: "2026-05-23"
updated: "2026-05-23"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 105
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132485435616313561"]
fetched_at: "2026-12-26T15:43:15.970144+00:00"
---

# Multi-Timeframe Volatility Dashboard

## 出来ること

- READMEの説明では、VIX、VVIX、MOVE、VXN、OVX、GVZとVVIX/VIX比を1つのパネルに表示する。各指数の表示切替、中央値を基準にした色分け、前日比、パネル位置と文字サイズの設定がある。データは日次の終値で、売買シグナルを出さない観察用ツールとされている。これらはREADMEに記載された機能説明であり、独立した動作確認や取引上の有効性を示すものではない。

## 目的・背景

- 作者は、複数の市場のボラティリティ環境を確認するために6つのチャートを開いていたことから、このパネルを作ったとREADMEで説明している。作者は自身について、システマティック先物取引を運用していると述べている。

## 依存関係

- READMEでは、TradingViewのPine EditorにPine Script v6のソースを貼り付けて使う手順を案内している。追加の依存パッケージについては記載がない。

## 実行条件

- TradingView上でPine Script v6を利用する。READMEによると、CBOEとTVCの公開フィードから取得する日次データを表示し、リアルタイム値ではない。TradingViewのプランやアカウント等の追加条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでPine Editorを開き、リポジトリ内の`MTF_Volatility_Dashboard.pine`の内容を貼り付ける。Saveを押してからAdd to chartを選ぶ。表示設定はインジケーターの歯車アイコンから開く。

## 変更履歴

- 2026-12-26: 初回登録
