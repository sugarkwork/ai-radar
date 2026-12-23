---
name: "Tatanka Trading Free Indicators"
genre: "finance-quant"
url: "https://github.com/tatankatrading/tatanka-indicators"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はOrder Flow HeatmapというPine Script v6の統合指標として説明しているが、対象READMEはTatanka TradingのNinjaTrader 8・TradingView向け複数指標を明記している。 元投稿のOrder Flow Heatmap、買売気泡、Delta、CVD、VWAPの統合集成は添付READMEでは確認できない。対象はNinjaTrader 8とTradingView向け指標集。収益性や売買判断への有効性は確認されていない。"
repo: "tatankatrading/tatanka-indicators"
stars: 11
forks: 4
open_issues: 0
size_kb: 6392
language: "C#"
created: "2026-10-02"
updated: "2026-11-16"
archived: false
license: "MPL-2.0"
commits_30d: 0
commits_90d: 66
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135388965951914454"]
fetched_at: "2026-12-23T22:11:07.310937+00:00"
---

# Tatanka Trading Free Indicators

## 出来ること

- AMT Toolkit、TPO Profile、If/Then、1hr 21 EMA、Gap Analysisを提供。NinjaTrader専用のLevel Lines、Session・Periodic・Auto Anchored Volume Profileも収録。TPOは30分ごとの文字、POC、価値領域、ヒートマップを表示する。READMEによれば売買シグナルや取引推奨は提供しない。

## 目的・背景

- Auction Market Theoryに基づき、価格の価値領域、均衡・トレンド、出来高分布、RTH開始時のギャップなどをチャート上で観察するための指標集。

## 依存関係

- NinjaTrader版はNinjaTrader 8のNinjaScript、TradingView版はPine Scriptを使用する。追加の外部ライブラリ要件はREADMEに記載なし。

## 実行条件

- NinjaTrader版とTradingView版で利用可能な指標が異なる。AMT Toolkitの推奨設定はETH取引時間、分足、90日分のデータ。年次プロファイル利用時は400日分、Tick Replayはオフ。コードはMPL-2.0で、改変版を配布する場合は対象ファイルを同ライセンスで維持し著作権表示を残す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- NinjaTrader 8用のZIPをREADMEのDownloadから取得し、展開せずControl CenterのTools → Import → NinjaScript Add-Onで選択する。チャートを右クリックしてIndicatorsから追加する。TradingView版はREADMEの各指標リンクを参照。

## 変更履歴

- 2026-12-23: 初回登録
