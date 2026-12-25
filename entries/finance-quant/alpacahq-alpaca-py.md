---
name: "Alpaca-py"
genre: "finance-quant"
url: "https://github.com/alpacahq/alpaca-py"
flags: ["unverified"]
risk_notes: "APIの料金・データ提供範囲の詳細は添付READMEでは確認できない。サービス利用には原則としてアカウントとAPIキーが必要。"
repo: "alpacahq/alpaca-py"
stars: 1649
forks: 444
open_issues: 63
size_kb: 4998
language: "Python"
created: "2022-02-19"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 22
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:35:15.468927+00:00"
---

# Alpaca-py

## 出来ること

- AlpacaのREST・WebSocket・SSE APIにアクセスするPython SDK。株式・暗号資産・オプションの市場データ取得やストリーミング、Trading API、Broker APIへのアクセス用クライアントを提供する。履歴データ取得には銘柄別のリクエストモデルを使用する。

## 目的・背景

- 市場データを利用する定量分析や投資アプリの開発向け。READMEではアルゴリズム取引戦略の構築やブローカー向けアプリ開発を用途として挙げている。予測精度や収益性を示す実績は確認していない。

## 依存関係

- READMEによると、実行時のデータモデル検証にPydanticを使用する。その他の依存パッケージの詳細は添付READMEに記載がない。

## 実行条件

- Python 3.11以上。Alpacaサービスの利用には原則としてアカウントとAPIキーが必要。Trading APIとBroker APIにはそれぞれサンドボックス用のキーがある。READMEの暗号資産履歴データ取得例ではキー不要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上の環境で `pip install alpaca-py` を実行する。暗号資産の履歴データ取得例では `CryptoHistoricalDataClient` を作成し、銘柄・時間足・開始日時を指定した `CryptoBarsRequest` を `get_crypto_bars()` に渡す。

## 変更履歴

- 2026-12-25: 初回登録
