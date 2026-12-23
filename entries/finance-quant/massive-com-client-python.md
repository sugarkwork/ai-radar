---
name: "Massive Python Client"
genre: "finance-quant"
url: "https://github.com/massive-com/client-python"
flags: ["unverified"]
risk_notes: "READMEでは無料枠の利用制限によりレート制限エラーが起こり得るとしていますが、具体的な上限や料金条件はこの資料から確認できません。予測・シミュレーション・実取引の機能や効果はREADMEで確認できません。"
repo: "massive-com/client-python"
stars: 1523
forks: 362
open_issues: 24
size_kb: 2843
language: "Python"
created: "2019-10-21"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 31
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:46:22.745247+00:00"
---

# Massive Python Client

## 出来ること

- 公式READMEによると、MassiveのREST APIとWebSocket API向けPythonクライアントです。RESTの例には株価集計値、最終取引、取引一覧、最終気配値、気配値一覧の取得があります。投稿にある市場予測やバックテストの検証機能はREADMEで確認できません。

## 目的・背景

- READMEは、Massive APIへの接続に使う公式Pythonクライアントとして案内しています。大量のデータを扱う場合は、APIエンドポイントでサポートされる最大limitの利用を性能上のヒントとして挙げています。

## 依存関係

- READMEに記載されたインストール方法は `pip install -U massive` です。追加の依存パッケージ一覧は提示されたREADME範囲では確認できません。

## 実行条件

- Python 3.10以上が必要です。RESTClientの利用例ではAPIキーを指定します。無料API枠には利用制限があり、超過時にレート制限エラーとなる可能性があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -U massive` でインストールします。
2. `from massive import RESTClient` を読み込み、`client = RESTClient(api_key="自分のAPIキー")` のようにクライアントを作成します。
3. `client.list_aggs(ticker="AAPL", multiplier=1, timespan="minute", from_="2023-01-01", to="2023-06-13", limit=50000)` のようにAPIメソッドを呼び出します。
この手順はREADMEの例に基づきます。APIキーの登録や呼び出しは行っていません。

## 変更履歴

- 2026-12-23: 初回登録
