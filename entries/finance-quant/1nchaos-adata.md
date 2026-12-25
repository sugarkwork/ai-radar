---
name: "AData"
genre: "finance-quant"
url: "https://github.com/1nchaos/adata"
flags: ["unverified"]
risk_notes: "公開APIには利用制限が生じる可能性がある。料金、登録要否、港米株対応は添付READMEでは確認できない。金融データの正確性や取得成功率は独立検証していない。"
repo: "1nchaos/adata"
stars: 5521
forks: 725
open_issues: 29
size_kb: 1722
language: "Python"
created: "2023-05-23"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:10:10.582367+00:00"
---

# AData

## 出来ること

- READMEによると、A株の銘柄コード、日足・週足・月足、当日分時系列、指数構成銘柄、配当、概念銘柄などを取得できる。複数のデータ源を切り替える設計を説明している。

## 目的・背景

- 個人の定量分析向けにA株の市場データを提供するPython SDK。取引注文や利益を保証する機能は添付READMEから確認できない。

## 依存関係

- READMEはPyPIのadataパッケージの導入を案内している。個別の依存パッケージとバージョンは添付部分では不明。

## 実行条件

- Python環境と公開データ接口への通信が必要。READMEにはグローバルなプロキシ設定方法がある。OS別の対応条件とPythonの最低バージョンは添付部分では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pip install adata で導入し、import adata の後に adata.stock.info.all_code() で銘柄コードを取得する。株価取得例は adata.stock.market.get_market(stock_code='000001', k_type=1, start_date='2021-01-01')。

## 変更履歴

- 2026-12-25: 初回登録
