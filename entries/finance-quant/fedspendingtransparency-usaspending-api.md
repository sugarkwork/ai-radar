---
name: "USAspending API"
genre: "finance-quant"
url: "https://github.com/fedspendingtransparency/usaspending-api"
repo: "fedspendingtransparency/usaspending-api"
license: "CC0-1.0"
stars: 478
language: "Python"
created: "2016-08-10"
updated: "2026-12-21"
forks: 178
open_issues: 91
commits_30d: 90
commit_cadence: "daily"
commits_90d: 100
size_kb: 108184
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:46:27.985075+00:00"
---

# USAspending API

## 出来ること

- USAspending.govが連邦支出データを取得するために利用するAPI。READMEは、DATA Actの一環として公開される連邦支出データを扱うと説明している。

## 目的・背景

- USAspending.gov向けに連邦支出データを提供する公開ソフトウェアとして説明されている。投稿では、連邦支出の調査に使うデータ接続先として紹介されている。

## 依存関係

- 開発環境ではDocker、Docker Compose、Unix系シェル、Git、Makeが必要。Dockerを使わない場合はPostgreSQL 16.x、OpenSearch 2.9、Python 3.12、uvなどを用意する。

## 実行条件

- READMEの開発手順は、リポジトリをcloneし、環境変数を設定してDockerイメージを構築する構成。PostgreSQLデータベースが必要で、APIの一部エンドポイントはOpenSearchを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開発環境手順は、リポジトリをcloneし、`.env.template`から`.env`を作成、`docker compose --profile usaspending build`でイメージを構築する。その後、PostgreSQLを起動してDBスキーマを更新する。これは開発環境のセットアップ手順であり、利用者向けAPI呼び出し手順ではない。

## 変更履歴

- 2026-12-22: 初回登録
