---
name: "ClickStack"
genre: "other"
url: "https://github.com/ClickHouse/ClickStack"
repo: "ClickHouse/ClickStack"
license: "MIT"
stars: 10179
forks: 549
open_issues: 283
size_kb: 89871
language: "TypeScript"
created: "2023-09-13"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133728255668572637"]
fetched_at: "2026-12-24T19:57:42.409027+00:00"
---

# ClickStack

## 出来ること

- ClickHouse上のログ、メトリクス、セッションリプレイ、トレースを相関・検索し、可視化できます。READMEには、アラート、ダッシュボード、ライブテール、APM、OpenTelemetry対応も記載されています。

## 目的・背景

- 本番環境の問題調査で、ログやトレースなどの情報を一か所で検索・可視化することを目的とするツールです。

## 依存関係

- 一体型DockerイメージにはClickHouse、ClickStack UI、OpenTelemetry Collector、MongoDBが含まれます。既存のClickHouseを使う構成や、本番向けの構成は別途デプロイ手順を参照してください。

## 実行条件

- Dockerで一体型イメージを起動できます。テスト用途にはRAM 4GB以上、2コア以上を推奨。ファイアウォール配下ではUI用8080、API用8000、OTel Collector用4318ポートの開放・転送が必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `docker run -p 8080:8080 -p 4317:4317 -p 4318:4318 docker.clickhouse.com/clickhouse/clickstack-all-in-one` を実行し、ClickStack UIへアクセスします。アプリのテレメトリ送信には、ClickStackのSDKまたはOpenTelemetry SDKによる計装が必要です。

## 変更履歴

- 2026-12-24: 初回登録
