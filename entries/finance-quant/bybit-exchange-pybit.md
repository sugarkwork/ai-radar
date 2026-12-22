---
name: "pybit"
genre: "finance-quant"
url: "https://github.com/bybit-exchange/pybit"
repo: "bybit-exchange/pybit"
license: "unknown"
stars: 684
language: "Python"
created: "2022-02-11"
updated: "2026-12-21"
forks: 14
open_issues: 27
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 35
size_kb: 1081
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報で確認できず不明です。READMEには注文送信の例がありますが、実際の動作や取引結果は確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:42:02.883063+00:00"
---

# pybit

## 出来ること

- READMEはpybitをBybitのHTTPおよびWebSocket API向けPythonコネクターと説明しています。例では注文板の取得と、USDCオプションの一括注文送信を示しています。これらはREADME記載の機能と例であり、実際の接続や取引結果は確認していません。

## 目的・背景

- READMEによると、pybitはPython 3向けの軽量なコネクターとして作られ、現在はBybit従業員がメンテナンスしています。

## 依存関係

- READMEはrequests、websocket-client、およびPython組み込みモジュールを使用すると記載しています。

## 実行条件

- README記載の要件はPython 3.10以上です。インストール方法は `pip install pybit` です。ライセンスは取得済み情報で確認できず不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って `pip install pybit` を実行し、`from pybit.unified_trading import HTTP` でHTTPクライアントを読み込みます。続けて `HTTP(testnet=False, api_key=..., api_secret=...)` のようにセッションを作成し、`session.get_orderbook(category="linear", symbol="BTCUSDT")` で注文板を取得する例が示されています。READMEには注文送信例もありますが、実取引に関する判断や注文は行いません。

## 変更履歴

- 2026-12-22: 初回登録
