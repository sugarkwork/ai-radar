---
name: "Hasura GraphQL Engine"
genre: "other"
url: "https://github.com/hasura/graphql-engine"
repo: "hasura/graphql-engine"
license: "Apache-2.0"
stars: 32130
language: "TypeScript"
created: "2018-06-18"
updated: "2026-12-24"
forks: 2888
open_issues: 1530
commits_30d: 56
commit_cadence: "daily"
commits_90d: 100
size_kb: 5281621
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137564731795722489"]
fetched_at: "2027-01-02T00:19:09.125380+00:00"
---

# Hasura GraphQL Engine

## 出来ること

- Hasura GraphQL Engineは、データへのアクセスを単一の構成可能なAPIエンドポイントとして提供する。READMEでは、V2を現行の安定版、V3をHasura DDNを支えるエンジンとして説明している。V3はPostgreSQLとその派生、MongoDB、ClickHouse、MS SQL Serverをサポートし、TypeScript、Python、Go Connector SDKによる独自ビジネスロジックにも対応すると記載されている。

## 目的・背景

- モダンなアプリケーション構築を支援し、複数のデータソースへのアクセスを単一のAPIエンドポイントにまとめることを目的とする。

## 依存関係

- V3はデータソース接続にData Connectorを利用し、READMEはConnector SDKとしてTypeScript、Python、Goを挙げている。具体的な依存パッケージやバージョンはREADME本文に記載がない。

## 実行条件

- V3の対応データベースとしてPostgreSQLとその派生、MongoDB、ClickHouse、MS SQL Serverが記載されている。OS、必要な実行環境、各データベースの対応バージョンはREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- V3のコードだけを取得する場合、README記載の手順は `git clone --no-checkout https://github.com/hasura/graphql-engine.git --depth 1`、リポジトリへ移動、`git sparse-checkout init --cone`、`git sparse-checkout set v3`、`git checkout @`。初回の大容量クローンを避けたい場合の手順として紹介されている。

## 変更履歴

- 2027-01-02: 初回登録
