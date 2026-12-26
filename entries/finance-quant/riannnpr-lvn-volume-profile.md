---
name: "Volume Profile LVN"
genre: "finance-quant"
url: "https://github.com/riannnpr/LVN-Volume-Profile"
repo: "riannnpr/LVN-Volume-Profile"
license: "unknown"
stars: 17
language: "unknown"
created: "2026-12-23"
updated: "2026-12-24"
forks: 5
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 651
archived: false
flags: ["unverified"]
risk_notes: "READMEは分析・教育用で金融助言ではないと説明しています。収益性や売買シグナルの有効性を示すバックテスト・独立検証の情報はREADMEにありません。投稿本文が説明するChanlun機能やAI連携は、このリポジトリのREADMEでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136636173661725023"]
fetched_at: "2026-12-26T02:24:00.798348+00:00"
---

# Volume Profile LVN

## 出来ること

- TradingView向けのVolume Profileインジケーターです。トレンド中のスイングを検出し、各レッグに出来高プロファイルを描画して、POCに近いLow Volume Node（LVN）を表示します。POC、VAH、VALを表示でき、LVNゾーンはローソク足の実体全体が抜けるまで右方向へ延長されます。未確定のレッグも表示できます。

## 目的・背景

- 手動で範囲を指定せずにスイングごとのプロファイルを作成し、価格ごとの出来高分布とLVNをチャート上で確認するためのインジケーターです。READMEは分析・教育用とし、金融助言ではないとしています。

## 依存関係

- TradingViewで利用するPine Script v6のインジケーターです。下位時間足データを使ってプロファイルを構成します。READMEに外部ライブラリや追加依存関係の記載はありません。

## 実行条件

- TradingViewのチャートで利用します。自動下位時間足設定では、チャート時間足に応じて1分、3分、15分、1時間、4時間のデータを選択します。自動設定を無効にした場合の手動下位時間足の初期値は1分です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewの「Volume Profile LVN」ページを開いて「Use on chart」をクリックします。ソースから使う場合は、README記載のPine Scriptファイルをコピーし、TradingViewのPine Editorに貼り付けて保存し、チャートに追加します。

## 変更履歴

- 2026-12-26: 初回登録
