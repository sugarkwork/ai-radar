---
name: "TradingView Indicators"
genre: "finance-quant"
url: "https://github.com/matt0733/tradingview-indicators"
repo: "matt0733/tradingview-indicators"
license: "unknown"
language: "unknown"
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEに記載された機能・説明であり、独立した実機検証は未実施。SMT比較市場のリアルタイムデータがない場合、TradingViewで遅延し、ライブのSMT表示が遅れるか欠落することがある。ライセンスはCC BY-NC 4.0で、商用利用には許可が必要。 GitHub APIでライセンスを確認できていません。"
stars: 2
forks: 1
open_issues: 0
size_kb: 281
created: "2026-09-30"
updated: "2026-12-24"
commits_30d: 9
commits_90d: 73
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136842438362980422"]
fetched_at: "2026-12-26T18:39:02.938411+00:00"
---

# TradingView Indicators

## 出来ること

- 作者のREADMEによると、Pine Script v6のインジケーター9種を収録。SMT Divergenceはチャートと比較市場（既定はES、YM）の間の乖離を表示。ほかに、過去の月・週・日高安値やプレマーケット高安値、Quarterly Theoryのtrue open、NWOG/NDOG/RTHギャップと中間・四分位水準、Asia・London・NY AM・Lunch・NY PMのセッション範囲、トレンドクラウドと反転アラートなどがある。一部はTradingView Bar Replay向けとREADMEに記載。これは作者の機能説明であり、取引上の有効性を示す独立検証ではない。

## 目的・背景

- READMEでは、日中の先物取引とICTスタイルの取引向けとして説明され、対象例にMNQ/NQなどの株価指数先物、金属、エネルギー、米国債が挙げられている。

## 依存関係

- TradingViewのPine Editorを使い、インジケーターの.pineファイルの内容を貼り付けて保存・チャートに追加する手順がREADMEにある。SMT Divergenceは比較市場のデータを参照し、リアルタイムデータがない場合はTradingViewで遅延してライブ表示が遅れるか欠落する可能性があるとREADMEに記載。

## 実行条件

- TradingView上で利用するPine Script v6インジケーター。作者のREADMEでは時刻は特記がない限りニューヨーク時間としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象の.pineファイルを開いて内容をコピーし、TradingViewのPine Editorで「Open → New indicator」を選択。エディターの内容を置き換えて保存し、「Add to chart」をクリックする。更新時に入力設定が追加・並べ替えされている場合、既存インジケーターをチャートから削除して再追加するようREADMEに案内がある。

## 変更履歴

- 2026-12-26: 初回登録
