---
name: "Dagster"
genre: "other"
url: "https://github.com/dagster-io/dagster"
repo: "dagster-io/dagster"
license: "Apache-2.0"
language: "Python"
created: "2018-04-30"
updated: "2026-12-23"
forks: 2516
open_issues: 2648
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1551895
archived: false
stars: 16582
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135769400087392262"]
fetched_at: "2026-12-24T05:16:27.906991+00:00"
---

# Dagster

## 出来ること

- Python関数でデータ資産を宣言し、資産間の依存関係をもとに実行・更新する。READMEは、統合されたリネージと可観測性、テスト可能性、複数ツールを扱うオーケストレーションを機能として説明している。

## 目的・背景

- テーブル、データセット、機械学習モデル、レポートなどのデータ資産を開発・保守するためのツール。ローカル開発からテスト、ステージング、本番運用までを想定している。

## 依存関係

- READMEのクイックスタート例は`uv`で`dagster`、`dagster-webserver`、`dagster-dg-cli`を追加する。READMEの資産例ではpandasとscikit-learnも使用している。

## 実行条件

- READMEによると、PyPIで利用でき、Python 3.9〜3.14を公式サポート。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`uv add dagster dagster-webserver dagster-dg-cli`を実行して導入する。Python関数に`@dg.asset`を付けて資産を定義し、関数の引数で他の資産を参照して依存関係を表現する。

## 変更履歴

- 2026-12-24: 初回登録
