---
name: "finvizfinance"
genre: "finance-quant"
url: "https://github.com/lit26/finvizfinance"
repo: "lit26/finvizfinance"
license: "MIT"
stars: 1834
language: "Python"
created: "2020-07-23"
updated: "2026-11-18"
forks: 297
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 29
size_kb: 7505
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:41:10.909829+00:00"
---

# finvizfinance

## 出来ること

- FinVizから株価チャート、ファンダメンタル・テクニカル情報、インサイダー情報、株式ニュースを取得できる。READMEには、複数銘柄を条件で比較するスクリーナー、経済カレンダー、決算日による銘柄の分類、先物パフォーマンスの取得例もある。機能はREADMEの説明に基づく。

## 目的・背景

- FinVizサイトの金融情報をPythonから収集・参照するためのパッケージ。

## 依存関係

- README記載の基本導入方法は `pip install finvizfinance`。Excel出力には `pip install finvizfinance[excel]` の追加指定が必要と説明されている。

## 実行条件

- Pythonパッケージとして利用する。READMEにはPythonバージョンのバッジがあるが、添付内容から対応バージョンの具体的な範囲は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install finvizfinance` で導入し、例えば `from finvizfinance.screener.overview import Overview`、`foverview = Overview()`、`foverview.set_filter(filters_dict={'Index':'S&P 500','Sector':'Basic Materials'})`、`df = foverview.screener_view()` の順に実行する。

## 変更履歴

- 2026-12-27: 初回登録
