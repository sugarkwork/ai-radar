---
name: "PineTS"
genre: "finance-quant"
url: "https://github.com/LuxAlgo/PineTS"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はMITと記述するが、対象リポジトリのREADMEはAGPL-3.0／Commercialと表記している。 元投稿のMITという記述はREADMEのAGPL-3.0／Commercial表記と食い違う。逆算RSI、ICT FVG、ATR動的フィルター、大周期K線投影の専用実装は添付READMEでは確認できない。"
repo: "LuxAlgo/PineTS"
stars: 1086
forks: 270
open_issues: 102
size_kb: 15742
language: "TypeScript"
created: "2025-01-30"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 8
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134298962278359193"]
fetched_at: "2026-12-23T22:41:18.756495+00:00"
---

# PineTS

## 出来ること

- READMEによると、Pine Script v5/v6をJavaScript環境で実行し、SMA・EMA・RSI・MACDなどの計算結果を系列として取得できる。複数時間足の処理にはrequest.security()を使用する。

## 目的・背景

- TradingView向けに書いた指標を自分の実行環境で計算し、アラートや分析処理に利用するためのランタイム。TradingViewとの公式な提携関係はないと明記されている。

## 依存関係

- npmパッケージpinetsを導入する。データはBinanceなどのプロバイダーまたは独自のOHLCV配列を使用できる。個別の依存パッケージ一覧は添付READMEに記載がない。

## 実行条件

- READMEはNode.js、Deno、Bun、ブラウザーを挙げる。ネイティブPine v6対応は実験的とされる。JavaScript関数を実行する場合は明示的なtrustedJavaScriptモードが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install pinets を実行する。
2. PineTSとProviderをpinetsから読み込む。
3. new PineTS(Provider.Binance, 'BTCUSDT', '1h', 100) で初期化する。
4. pineTS.run() にバージョン指定付きPine Scriptを渡す。
5. plot()の結果をplotsから取得する。

## 変更履歴

- 2026-12-23: 初回登録
