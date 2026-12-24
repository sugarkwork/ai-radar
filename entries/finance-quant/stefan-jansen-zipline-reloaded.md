---
name: "Zipline Reloaded"
genre: "finance-quant"
url: "https://github.com/stefan-jansen/zipline-reloaded"
repo: "stefan-jansen/zipline-reloaded"
license: "Apache-2.0"
stars: 2054
language: "Python"
created: "2021-02-25"
updated: "2026-12-23"
forks: 356
open_issues: 6
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 100
size_kb: 200984
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、このリポジトリはバグ・セキュリティ・互換性修正を継続し、新機能開発はML4T Backtestで行われる。バックテスト例は掲載されているが、投資成果や実運用での有効性は確認されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:19:13.181033+00:00"
---

# Zipline Reloaded

## 出来ること

- Pythonでイベント駆動型の取引戦略をバックテストする。READMEは、Pandas DataFrameによる過去データ入力とパフォーマンス統計の出力、移動平均などの統計へのアクセス、外部の統計・機械学習ライブラリとの利用を説明している。

## 目的・背景

- READMEによると、Zipline Reloadedは旧Ziplineを利用可能な状態に保つプロジェクトで、現在はバグ・セキュリティ・互換性修正を継続している。新機能開発はML4T Backtestで行われる。

## 依存関係

- READMEではNumFOCUS系ライブラリを含む依存関係と、pandasのバージョン制約が説明されている。リリース3.05はNumPy 2.0との互換性にPandas 2.2.2以上が必要とされ、リリース3.0ではpandas 2.0以上、SQLAlchemy 2.0超へ更新されたと記載されている。

## 実行条件

- README記載の次期リリースはPython 3.11〜3.14をサポートし、Python 3.14対応には次期リリース公開まで開発ソースが必要。Python 3.15は未対応。pipまたはconda-forgeから導入できる。例の市場データ取得にはNASDAQ Data LinkのAPIキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install zipline-reloaded` または `conda install -c conda-forge zipline-reloaded` で導入する。移動平均戦略のコードを用意し、NASDAQ Data LinkのAPIキーを環境変数`QUANDL_API_KEY`に設定して`zipline ingest -b quandl`を実行した後、`zipline run -f dual_mavg.py --start 2000-1-1 --end 2018-1-1`の形式で実行する。READMEは実行結果を`dma.pickle`に保存すると説明している。

## 変更履歴

- 2026-12-24: 初回登録
