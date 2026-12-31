---
name: "AFTS3"
genre: "finance-quant"
url: "https://github.com/septem9907/afts3"
repo: "septem9907/afts3"
license: "GPL-3.0"
stars: 2
language: "Python"
created: "2026-12-01"
updated: "2026-12-23"
forks: 1
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 35428
archived: false
flags: ["unverified"]
risk_notes: "投稿者は同梱サンプルデータの銘柄・期間が限られると述べているが、添付READMEではデータの内容や条件を確認できない。投稿者の説明であり、独立した実測ではない。バックテスト例は学習・戦略検討向けで、将来の成績を示すものではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/_zheergen/status/2138288377158119884"]
fetched_at: "2026-12-31T06:28:37.405867+00:00"
---

# AFTS3

## 出来ること

- 先物取引戦略の章別レシピを実行し、設定ファイルを使ったバックテストを行える。結果にリターン系列がある場合、レポート、資金曲線、ドローダウン図、リターンデータを書き出す。

## 目的・背景

- Robert Carver著『Advanced Futures Trading Strategies』のサンプルコードを、インストール可能なPythonパッケージと実行可能なノートブック形式の章別教材に再構成したプロジェクト。

## 依存関係

- READMEはPython 3.12以上とpandas 3を対象としている。依存パッケージの個別一覧は添付READMEの範囲では確認できない。

## 実行条件

- READMEによると、リポジトリをチェックアウトした状態で実行する。`uv`を使い、プロジェクトディレクトリで `uv sync` を実行してからコマンドを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv sync`、`uv run jupyter lab` の順に実行し、`book/` のノートブックを章ごとに学習する。第11章の例は `uv run afts3 chapter 11 --out outputs/c11`。READMEでは出力先に `report.md`、リターン結果がある場合は `equity.png`、`drawdown.png`、`returns.parquet` が書き出されると説明している。

## 変更履歴

- 2026-12-31: 初回登録
