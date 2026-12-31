---
name: "TPO Market Profile"
genre: "finance-quant"
url: "https://github.com/Horth168/tpo-market-profile"
repo: "Horth168/tpo-market-profile"
license: "MPL-2.0"
stars: 1
language: "unknown"
created: "2026-12-09"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 21443
archived: false
flags: ["unverified"]
risk_notes: "READMEはTradingView無料プランで動作すると記載する一方、必要なチャート時間足を1m・5m・15m・30mと限定している。データフィードと時間足に結果が依存し、動作や売買上の有効性は独立検証されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/_zheergen/status/2138231739122377080"]
fetched_at: "2026-12-31T06:44:26.435685+00:00"
---

# TPO Market Profile

## 出来ること

- TradingView向けのPine Script v6インジケーター。セッションごとの文字ベースのTPOプロファイル、POC、VAH、VAL、Single Prints、Naked POC、Initial Balanceと延長線、TPO midpoint、セッション始値・終値、前セッションの主要水準、ダッシュボード、各種アラートを表示する。作者は教育およびチャート分析用と説明し、売買シグナルや投資助言を提供しないとしている。

## 目的・背景

- TPOは価格ごとに取引された量ではなく、その価格帯が取引された時間帯の数を集計するMarket Profile表示。READMEでは、初期設定で30分ごとに期間を区切り、各期間に文字を割り当てると説明している。

## 依存関係

- TradingViewのPine Editorでソースを保存し、チャートに追加して使用する。READMEは無料プランで利用可能と記載。結果はデータフィードとチャート時間足に依存する。

## 実行条件

- READMEが指定するチャート時間足は1m、5m、15m、30m。セッションは銘柄の取引日、New York、London、Asia、またはタイムゾーン付きのカスタムセッションから選べる。既定TPO期間は30分。過去最大30セッションを表示するが、TradingViewのスクリプトあたり500ラベル制限により古い表示が落ちる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリの `TPO_Market_Profile.pine` の全コードをコピーし、TradingViewのチャートでPine Editorを開いて貼り付ける。保存して「Add to chart」を選択し、1m・5m・15m・30mのいずれかの時間足を使う。文字がローソク足の背後に隠れる場合は、インジケーターのメニューから「Visual order → Bring to front」を選ぶ。

## 変更履歴

- 2026-12-31: 初回登録
