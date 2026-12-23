---
name: "Orderbook"
genre: "finance-quant"
url: "https://github.com/bmoscon/orderbook"
repo: "bmoscon/orderbook"
license: "GPL-3.0"
stars: 324
language: "Python"
created: "2020-11-25"
updated: "2026-11-05"
forks: 62
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3843
archived: false
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。注文執行、価格予測、収益性を示す根拠はREADMEにない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:03:26.112060+00:00"
---

# Orderbook

## 出来ること

- C実装のL2/L3板データ構造をPythonから利用する。売買両側の価格順アクセス、深度制限、辞書・リストへの変換を提供するとREADMEは説明する。KRAKEN、OKX/OKCOIN、BITGET、BITFINEX形式のCRC32チェックサムを計算できる。

## 目的・背景

- 板情報の保持と参照、取引所が配信したチェックサムとの比較に使う。READMEは高速と説明しているが、添付範囲から性能値や取引成績は確認できない。

## 依存関係

- READMEはuvを推奨する。リポジトリからのインストールにはCコンパイラが必要。Coinbaseの取得例はrequestsを使用する。

## 実行条件

- README記載の対応環境はPython 3.13以上。OSの対応範囲は添付READMEでは不明。max_depthは既定で無制限。max_depth_strict=Trueでは深度外のレベルが削除される。GPLv3表記。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `uv add order-book`、または環境へ `uv pip install order-book` を実行する。`from order_book import OrderBook` で読み込み、`ob = OrderBook()` を作成する。`ob.bids = {100: "1.5"}`、`ob.asks = {101: "2.0"}` を設定し、`ob.bids.index(0)` で最良買値と数量を参照する。

## 変更履歴

- 2026-12-23: 初回登録
