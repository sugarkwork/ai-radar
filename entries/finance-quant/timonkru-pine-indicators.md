---
name: "Pine Indicators"
genre: "finance-quant"
url: "https://github.com/Timonkru/pine-indicators"
flags: ["unverified"]
risk_notes: "TradingViewのプラン、取引所データへのアクセス権、データ料金などの利用条件はREADMEから確認できない。戦略のバックテスト期間や手数料の具体的な設定値、実取引での成績は不明。"
repo: "Timonkru/pine-indicators"
stars: 3
forks: 1
open_issues: 0
size_kb: 396
language: "unknown"
created: "2026-07-09"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/_zheergen/status/2137863961068601465"]
fetched_at: "2026-12-29T16:16:11.646686+00:00"
---

# Pine Indicators

## 出来ること

- TradingView向けに、先物出来高を参照する出来高プロファイルやVWAP、セッション分析、注文ブロック、流動性スイープなどのPineスクリプトを提供する。オプションチェーンを手入力するGamma Exposure分析、インプライド日次レンジ、RSI(2)のシグナルとStrategy Tester用スクリプトも含む。READMEはRSI戦略についてコストを考慮した初期設定を説明しているが、成績は示していない。

## 目的・背景

- 日中・スイング取引の分析向けツール集。READMEによると、一部のツールはチャートの価格を維持しながら対応する先物の出来高を参照する。CFDや現物指数の価格と先物の出来高を組み合わせる分析に使う設計で、金融助言ではなく教育・分析用とされる。

## 依存関係

- TradingViewのPine Script v6を使用する。一部の指標は対応する先物の出来高を参照する。Gamma Exposureの指標にはオプションチェーンの手入力が必要。

## 実行条件

- TradingView上での利用を想定する。READMEはNASDAQ、ダウ、DAX、S&P、FTSEに対応する先物の自動検出と手動指定を説明している。利用可能な市場データやプランの条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEで対象の指標を選び、対応する.pineファイルを確認する。先物出来高を使う指標では対象チャートと先物の対応を確認し、Gamma Exposureを使う場合はオプションチェーンを用意する。

## 変更履歴

- 2026-12-29: 初回登録
