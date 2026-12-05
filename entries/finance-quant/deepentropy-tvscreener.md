---
name: "TradingView Screener API (tvscreener)"
genre: "finance-quant"
url: "https://github.com/deepentropy/tvscreener"
repo: "deepentropy/tvscreener"
license: "Apache-2.0"
stars: 1775
language: "JavaScript"
created: "2023-08-02"
updated: "2026-11-01"
forks: 251
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 27
size_kb: 4008
archived: false
flags: ["unverified"]
risk_notes: "READMEはTradingViewの利用規約に従う必要があると記載しています。実際のデータ取得可否や利用条件はここでは検証していません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119627537467027755"]
fetched_at: "2026-11-23T01:16:25.598523+00:00"
---

# TradingView Screener API (tvscreener)

> 出典の確認日時: 2026-11-23 01:15 UTC ～ 2026-11-23 01:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、株式・ETF・FX・暗号資産・債券・先物・オプション・指数・経済指標などのスクリーナーを照会し、フィルター、プリセット、カレンダー、財務情報、ニュース、開示資料などを取得できます。取得結果をPandas DataFrameで扱う例や、定期取得のストリーミング例も掲載されています。

## 目的・背景

- TradingViewのスクリーナーが公開するデータにPythonからアクセスするための、非公式のサードパーティーライブラリです。TradingViewとの提携・承認・関係はないとREADMEに記載されています。

## 依存関係

- 基本的な導入例は `pip install tvscreener` です。MCPサーバー機能には `pip install tvscreener[mcp]` と記載されています。その他の依存関係の詳細は、提供されたREADME抜粋では確認できません。

## 実行条件

- READMEはPythonライブラリとしての利用と、取得結果をPandas DataFrameで扱う例を示しています。データ取得にはTradingViewの利用規約が適用されると記載されています。対応Pythonバージョンや実際の取得可否は提供資料から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install tvscreener` で導入し、`import tvscreener as tvs`、`df = tvs.StockScreener().get()` のように呼び出す例がREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
