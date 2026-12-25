---
name: "Quickwit"
genre: "other"
url: "https://github.com/quickwit-oss/quickwit"
flags: ["unverified"]
risk_notes: "Elasticsearch/OpenSearch APIの互換性は一部に限られる。インデックス作成の高可用性はKafka利用時のみ。性能や費用の比較値は著者の主張であり、独立した実測は未確認。"
repo: "quickwit-oss/quickwit"
stars: 11894
forks: 651
open_issues: 877
size_kb: 93253
language: "Rust"
created: "2021-04-13"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 84
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136154185389244477"]
fetched_at: "2026-12-25T05:31:37.355592+00:00"
---

# Quickwit

## 出来ること

- READMEによると、全文検索、集計、ログ管理、分散トレースの検索に対応する。Elasticsearch互換API、OpenTelemetryのログ・トレース、Jaeger、Grafanaデータソースを案内している。Elasticsearch/OpenSearch互換APIは対応範囲の確認が必要。

## 目的・背景

- クラウドストレージ上のログやトレースを検索するための分散検索エンジン。READMEでは計算資源とストレージの分離、ステートレスなインデクサーと検索ノードを特徴としている。

## 依存関係

- READMEではAmazon S3、Azure Blob Storage、Google Cloud Storageなどを検索先として挙げる。必須依存ソフトウェアの一覧は添付READMEに記載されていない。

## 実行条件

- Kubernetes向けHelmチャートを案内している。検索の高可用性に対応し、インデックス作成の高可用性はKafkaソース利用時に限られる。OSや必要メモリの条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- [公式インストール手順](https://quickwit.io/docs/get-started/installation)を参照し、[Quickstart](https://quickwit.io/docs/get-started/quickstart)でStack Overflowデータセットの検索・集計を試す。既存クライアントを使う場合は[互換API一覧](https://quickwit.io/docs/reference/es_compatible_api)を確認する。

## 変更履歴

- 2026-12-25: 初回登録
