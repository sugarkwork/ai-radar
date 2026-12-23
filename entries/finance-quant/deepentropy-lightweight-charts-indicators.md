---
name: "lightweight-charts-indicators"
genre: "finance-quant"
url: "https://github.com/deepentropy/lightweight-charts-indicators"
flags: ["unverified"]
risk_notes: "元投稿のMarketCipherTrading、Pine Script v6、8脚本という説明は、添付READMEのTypeScript利用例からは確認できない。投稿のバックテスト成績や原版との関係も未確認。金融取引の実績を示す資料としては扱わない。 GitHub APIでライセンスを確認できていません。"
repo: "deepentropy/lightweight-charts-indicators"
stars: 375
forks: 88
open_issues: 1
size_kb: 19595
language: "TypeScript"
created: "2025-12-09"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 23
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134966811896791410"]
fetched_at: "2026-12-23T22:36:02.638886+00:00"
---

# lightweight-charts-indicators

## 出来ること

- lightweight-charts向けの指標計算と描画に利用できる。READMEは標準117、コミュニティ1707、ローソク足パターン45の計1869指標を掲載している。SMA、RSI、MACD、ボリンジャーバンドの計算例や、線・ラベル・テーブル等の描画例がある。

## 目的・背景

- チャートアプリにテクニカル指標の計算と可視化を組み込むためのライブラリ。指標によっては取引所の時間帯や別銘柄の価格データを必要とする。売買の有効性や収益性はREADMEから確認できない。

## 依存関係

- oakscriptjsは0.16.0以上0.18未満のpeer dependency。描画機能にはlightweight-charts 5が必要。別銘柄を参照する指標ではアプリ側から価格データを供給する。

## 実行条件

- 計算には時刻とOHLCVを含むバーを渡す。描画モジュールはES moduleとして提供される。チャートの可視範囲に依存する指標はスクロールやズーム時に再計算する。OSやNode.jsの最低バージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install lightweight-charts-indicators oakscriptjs lightweight-charts を実行する。
2. lightweight-charts-indicatorsからRSIを、oakscriptjsからBar型を読み込む。
3. OHLCVバー配列barsを用意し、RSI.calculate(bars, { length: 14 })で計算する。
4. 描画する場合はREADMEの例に従いIndicatorRendererを作成し、renderに指標、計算結果、bars、入力設定を渡す。

## 変更履歴

- 2026-12-23: 初回登録
