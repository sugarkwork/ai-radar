---
name: "Prediction Market Analysis"
genre: "finance-quant"
url: "https://github.com/Jon-Becker/prediction-market-analysis"
repo: "Jon-Becker/prediction-market-analysis"
license: "MIT"
stars: 4017
language: "Python"
created: "2025-11-22"
updated: "2026-12-10"
forks: 553
open_issues: 11
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 162032
archived: false
flags: ["unverified"]
risk_notes: "投稿者は36GB超・7200万件超のデータセットと説明している。READMEが確認できるのは事前収集データが36GiB圧縮とされる点までで、7200万件超という件数はREADMEでは確認できない。戦略の収益性や実運用成績は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KLin3s/status/2132878098903306606"]
fetched_at: "2026-12-26T09:14:12.382582+00:00"
---

# Prediction Market Analysis

## 出来ること

- PolymarketとKalshiの市場メタデータおよび取引履歴を収集し、Parquet形式で保存する。分析スクリプトを選択して実行し、図表や統計をPNG、PDF、CSV、JSONで出力できる。READMEは事前収集済みデータセットも案内している。

## 目的・背景

- 予測市場データの収集・保存と分析を行うためのフレームワーク。READMEには関連する予測市場研究の参考文献が掲載されている。

## 依存関係

- Python 3.9以上。依存関係のインストールにはuvを使用する手順が示されている。

## 実行条件

- README記載のセットアップ手順では、`uv sync`で依存関係を導入し、`make setup`で圧縮済みデータセット（36GiB）をダウンロード・展開する。データ収集は`make index`、分析は`make analyze`から実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`uv sync`を実行する。事前収集データを使う場合は`make setup`、新たに収集する場合は`make index`、分析を実行する場合は`make analyze`を使う。

## 変更履歴

- 2026-12-26: 初回登録
