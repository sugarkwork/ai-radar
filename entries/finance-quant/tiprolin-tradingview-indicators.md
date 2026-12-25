---
name: "TradingView Indicators"
genre: "finance-quant"
url: "https://github.com/tiprolin/tradingview-indicators"
repo: "tiprolin/tradingview-indicators"
flags: ["unverified"]
risk_notes: "READMEによるとCandle Volume POCは価格帯別出来高の近似であり、ティック単位の実測値ではない。Weekend High/Low Magnet以外の5本にはライセンスヘッダーがなく、適用条件はREADMEから確定できない。"
stars: 4
forks: 1
open_issues: 0
size_kb: 27
language: "unknown"
created: "2026-11-30"
updated: "2026-11-30"
archived: false
license: "MPL-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2133440313394135395"]
fetched_at: "2026-12-25T06:42:51.638640+00:00"
---

# TradingView Indicators

## 出来ること

- 作者tiprolinによる6種類のTradingView指標を収録。TPO Untapped nPOCsは再訪されていないPOCを日・週・月単位で表示し、通知に対応する。Candle Volume POCは下位時間足の出来高から各ローソク足のPOCを推定する。Volume Z-Scoreは出来高の標準偏差に応じて足を着色する。Average Price / Timeは指定した足を起点に価格滞在時間の平均と標準偏差帯を描く。Weekend High/Low Magnetは条件を満たした週末高安値を追跡する。EURUSD Swing High/Low Projectionは高値・安値の投射用指標で、作者は仕組みを理解したうえでの利用を求めている。

## 目的・背景

- 市場プロファイル、出来高分布、価格滞在時間などをTradingView上で研究するための指標集。READMEでは、TPOは30分足の値幅から再構成され、Candle Volume POCは下位時間足の出来高を価格帯に配分する近似と説明されている。投資成績や予測精度は示されていない。

## 依存関係

- TradingView向けのPine Scriptソースを収録。追加ライブラリの要否はREADMEに記載されていない。

## 実行条件

- Candle Volume POCの既定の下位時間足は15秒。Average Price / Timeの既定の集計足は1時間。Weekend High/Low Magnetは24時間365日取引される市場の標準時間足チャート向け。TradingViewの契約プランやデータの利用条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから目的の指標のTradingView公開ページを開くか、indicators/配下の対応する.pineファイルを参照する。POCの研究にはtpo-untapped-npocs.pineとcandle-volume-poc.pineが対応する。設定の既定値と近似方法を確認してチャート上で利用する。

## 変更履歴

- 2026-12-25: 初回登録
