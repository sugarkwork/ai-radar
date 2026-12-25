---
name: "Nasdaq Data Link Python Client"
genre: "finance-quant"
url: "https://github.com/Nasdaq/data-link-python"
repo: "Nasdaq/data-link-python"
stars: 627
forks: 96
open_issues: 29
size_kb: 115
language: "Python"
created: "2021-11-02"
updated: "2026-09-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:31:59.900180+00:00"
---

# Nasdaq Data Link Python Client

## 出来ること

- Nasdaq Data LinkのREST APIを利用し、時系列データと非時系列のデータテーブルを取得できる。READMEでは取得結果をpandasのDataFrameとして扱う例と、検索・メタデータ取得の案内がある。APIキー未設定時は取得データが制限される場合がある。

## 目的・背景

- 金融データをPythonの分析環境に取り込むための公式クライアント。投稿ではAI取引研究環境のデータ・分析用途に分類されている。READMEに示されるのはデータ取得機能であり、予測・バックテスト・実取引の実績は示されていない。

## 依存関係

- Python 3.7以上。取得例ではpandasのDataFrameを使用する。ローカル開発時はrequirements.txtで依存関係をセットアップする。

## 実行条件

- APIキーは環境変数NASDAQ_DATA_LINK_API_KEYまたは既定の~/.nasdaq/data_link_apikeyから設定できる。環境変数がファイルより優先される。SSL検証は既定で有効。OS別の対応範囲やデータの料金・利用上限はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install nasdaq-data-link` を実行する。
2. 必要に応じて環境変数 `NASDAQ_DATA_LINK_API_KEY` にAPIキーを設定する。
3. `import nasdaqdatalink` の後、`data = nasdaqdatalink.get('NSE/OIL')` で時系列を取得する。
4. `data.head()` で先頭行を確認する。データテーブルは `nasdaqdatalink.get_table('ZACKS/FC', ticker='AAPL')` で取得する。

## 変更履歴

- 2026-12-25: 初回登録
