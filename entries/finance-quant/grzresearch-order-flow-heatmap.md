---
name: "Order Flow Heatmap"
genre: "finance-quant"
url: "https://github.com/grzresearch/Order-Flow-Heatmap"
repo: "grzresearch/Order-Flow-Heatmap"
stars: 14
forks: 4
open_issues: 0
size_kb: 17
language: "unknown"
created: "2025-12-03"
updated: "2026-10-30"
archived: false
license: "MPL-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135540441990992359"]
fetched_at: "2026-12-23T22:02:29.680237+00:00"
---

# Order Flow Heatmap

## 出来ること

- 価格帯別出来高のヒートマップ、POC、Value Area、HVN/LVN、出来高バブル、推定デルタ・CVD、インバランス、VWAP、ダッシュボードを表示する。POC接触、インバランス、Value Area突破、高出来高のアラートを設定できる。

## 目的・背景

- TradingViewの過去の価格・出来高から注文フロー風の表示を生成する。実際のLevel 2板情報にはアクセスせず、現在の指値注文の所在は示さない。売買出来高は足内の終値位置から推定する。

## 依存関係

- TradingViewのPine EditorとPine Script v6を使用する。

## 実行条件

- TradingViewのチャートにオーバーレイとして追加する。設定画面のラベルはドイツ語。VWAPとそのバンドは日ごとにリセットされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでチャートとPine Editorを開く。order_flow_heatmap.pineの内容でエディターを置き換え、Save、Add to chartの順に操作する。

## 変更履歴

- 2026-12-23: 初回登録
