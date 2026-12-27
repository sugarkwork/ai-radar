---
name: "ClusterBreak"
genre: "finance-quant"
url: "https://github.com/Jferheart/clusterbreak"
repo: "Jferheart/clusterbreak"
license: "unknown"
stars: 25
language: "unknown"
created: "2026-09-30"
updated: "2026-09-30"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 21
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2132066071285055895"]
fetched_at: "2026-12-27T00:58:02.843803+00:00"
---

# ClusterBreak

## 出来ること

- READMEによると、Pine Script v5でBOS/MSSのゾーンを検出し、反転側のスイングが直前の反対ゾーン内に形成された場合に取引シグナルを出す。損切り・利確はゾーン倍率、固定ポイント、利確距離に対する割合から設定できる。上位足の構造と下位足のエントリー（即時またはゾーンへの戻り待ち）、取引時間帯、時間帯終了時や反対方向の構造ブレイク時の退出を設定可能。Webhook通知と、取引回数・勝率・ポイント・金額を表示する日次損益表も備える。

## 目的・背景

- 相場構造のブレイクを検出し、シグナル条件やストップ・利確の設定をチャート上で扱うためのTradingViewインジケーター。READMEでは金融助言ではないとし、日次損益表はスクリプト内のシミュレーションシグナルを集計するもので、実口座の約定を反映せず、手数料・スリッページも含まないと説明している。READMEの説明は機能仕様であり、将来の成績や実取引での有効性を示すものではない。

## 依存関係

- TradingViewチャートでPine Script v5インジケーターとして使用する。Webhook通知を使う場合は、利用者自身のキーとアカウント名を設定し、TradingViewで「Any alert() function call」条件のアラートを作成する必要がある。

## 実行条件

- TradingViewのチャートにスクリプトを追加し、Swing Point Length、Stop/TP mode、Trade Time Windowsなどの設定を確認する。Webhook通知は初期状態で無効。READMEは自動化をシミュレーション口座で十分にテストするよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. スクリプトをTradingViewチャートに追加する。2. Swing Point Length、Stop/TP mode、Trade Time Windowsを確認・設定する。3. Webhookを使う場合は、スクリプト上部のWEBHOOK_KEYに自身のキーを入力し、アカウント名を設定して「Send Webhook Alerts」を有効にし、条件「Any alert() function call」でアラートを作成する。

## 変更履歴

- 2026-12-27: 初回登録
