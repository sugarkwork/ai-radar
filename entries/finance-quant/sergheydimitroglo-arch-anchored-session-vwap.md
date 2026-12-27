---
name: "Anchored Session VWAP — SD Bands + Volume Signals"
genre: "finance-quant"
url: "https://github.com/sergheydimitroglo-arch/anchored-session-vwap"
repo: "sergheydimitroglo-arch/anchored-session-vwap"
license: "MIT"
stars: 23
language: "unknown"
created: "2026-04-27"
updated: "2026-04-27"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 91
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はClusterBreakのBOS/MSS市場構造シグナルを説明していますが、対象リポジトリのREADMEはセッションVWAPと標準偏差バンドのインジケーターを説明しています。 元投稿はBOS/MSSを使うClusterBreakを紹介していますが、READMEが説明するのはセッションアンカー付きVWAP、標準偏差バンド、出来高フィルターのインジケーターとバックテスト用strategyファイルです。README記載の取引例やパラメーターは作者の説明で、実用性・再現性は未確認です。READMEに記載のない実ファイルの内容は確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2132066071285055895"]
fetched_at: "2026-12-27T00:58:05.078069+00:00"
---

# Anchored Session VWAP — SD Bands + Volume Signals

## 出来ること

- READMEによると、セッション開始時にリセットするVWAP、1〜3段階の標準偏差バンド、出来高確認付きの売買マーカー、アラート、チャート上の状態表示を備えます。READMEにはTradingViewのバックテスター向けstrategyファイルも含むとあります。

## 目的・背景

- READMEは、出来高加重の標準偏差バンドでセッション中の価格分布を表示し、出来高条件を満たすバンド接触などをシグナル化するインジケーターとして説明しています。README中の取引例や効果の説明は作者による記述で、独立した成績確認ではありません。

## 依存関係

- TradingViewのPine EditorでPine Script v5のコードを扱う手順がREADMEに記載されています。追加ライブラリの依存関係はREADMEに記載されていません。

## 実行条件

- TradingViewのチャートとPine Editorを利用する手順がREADMEにあります。READMEは米国先物のNQ・ESのイントラデイ利用を主な想定とし、出来高データが信頼できる他の銘柄でも動作すると説明しています。利用環境の詳細な要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：TradingViewでチャートを開き、Pine Editorから新規Indicatorを作成。テンプレートを消して`SessionVWAP_SDBands.pine`の内容を貼り付け、保存してチャートに追加します。strategy版は新規Strategyを選び、`SessionVWAP_Strategy.pine`を使う手順です。

## 変更履歴

- 2026-12-27: 初回登録
