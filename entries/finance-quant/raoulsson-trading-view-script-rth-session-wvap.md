---
name: "RTH Session VWAP"
genre: "finance-quant"
url: "https://github.com/raoulsson/trading-view-script-rth-session-wvap"
repo: "raoulsson/trading-view-script-rth-session-wvap"
license: "MPL-2.0"
stars: 1
language: "Python"
created: "2026-07-08"
updated: "2026-12-06"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1924
archived: false
flags: ["unverified"]
risk_notes: "TradingView上での動作や計算精度は独立検証していません。READMEは粗い時間足ではセッション境界がバー単位になること、読み込み途中のセッションでは部分値になること、日次VWAPはチャート上で利用可能なバーのみを使うことを説明しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2133078256136200437"]
fetched_at: "2026-12-26T04:40:23.116117+00:00"
---

# RTH Session VWAP

## 出来ること

- TradingView向けPine Script v6指標で、アジア・欧州・ニューヨークのセッションVWAPと日次VWAPを描画し、各VWAPの標準偏差帯を個別に設定できます。各セッションのタイムゾーンと時間帯を選択し、カスタム時間も指定できます。READMEによると、各セッションは明示した市場タイムゾーンで計算され、夏時間を処理します。ニューヨークは既定で09:30–16:00 ETです。

## 目的・背景

- 作者は、チャートの表示タイムゾーンや市場ごとのセッション差に左右されず、各市場セッションのVWAPを個別に確認する用途を説明しています。READMEでは、日次VWAPはチャート上で利用可能なバーから計算され、RTHのみのチャートでは夜間出来高を含められないとしています。

## 依存関係

- TradingViewとPine Script v6が必要です。READMEの手順では、リポジトリ内のPineコードをTradingViewのPine Editorに貼り付けてチャートへ追加します。

## 実行条件

- TradingView上でPine Editorを開き、`rth-session-vwap.pine`の内容を貼り付けて「Add to chart」を選びます。既存のインスタンスに更新を反映する場合は、設定をリセットするか、古いインスタンスを削除して再追加します。セッション境界を正確に扱うには、開始・終了時刻に揃った時間足を選ぶようREADMEが案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の`rth-session-vwap.pine`を開き、コードをコピーします。
2. TradingViewのPine Editorに貼り付け、「Add to chart」を選びます。
3. 既存設定で既定値が反映されない場合は、設定の「Defaults → Reset settings」を実行するか、指標を削除して再追加します。

## 変更履歴

- 2026-12-26: 初回登録
