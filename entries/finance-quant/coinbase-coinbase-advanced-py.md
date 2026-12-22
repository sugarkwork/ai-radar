---
name: "Coinbase Advanced API Python SDK"
genre: "finance-quant"
url: "https://github.com/coinbase/coinbase-advanced-py"
repo: "coinbase/coinbase-advanced-py"
license: "Apache-2.0"
stars: 371
language: "Python"
created: "2023-12-06"
updated: "2026-10-19"
forks: 138
open_issues: 31
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 250
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:41:41.639118+00:00"
---

# Coinbase Advanced API Python SDK

## 出来ること

- Coinbase Advanced API用のPython SDK。READMEではREST API、Advanced Trade WebSocket API、Global Derivativesへの接続を案内し、リアルタイム市場データ、注文管理、注文執行のAPI機能を説明している。これらはREADMEに記載された機能であり、実際の市場データ取得や注文結果は独立確認していない。

## 目的・背景

- Coinbase Advanced APIへ接続するPythonコードを簡単に作成できるようにする公式SDKとして説明されている。

## 依存関係

- READMEには具体的な依存パッケージ一覧の記載なし。

## 実行条件

- Python向けSDK。利用にはCoinbase Developer Platform (CDP) APIキーとシークレットが必要とREADMEに記載されている。キー形式はEd25519を推奨し、既存のECDSAキーも対応するとしている。OSやPythonのバージョン要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip3 install coinbase-advanced-py` でインストールし、CDP APIキーとシークレットを環境変数 `COINBASE_API_KEY`、`COINBASE_API_SECRET` に設定する。Pythonで `from coinbase.rest import RESTClient`、`client = RESTClient()` としてクライアントを作成し、`client.get_accounts()` などを呼び出す。READMEには `market_order_buy(...)` の注文例もあるが、これは注文APIの使用例であり、実取引の実行・成果を確認したものではない。秘密情報をコードへ直接保存しないようREADMEは注意している。

## 変更履歴

- 2026-12-22: 初回登録
