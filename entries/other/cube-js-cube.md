---
name: "Cube Core"
genre: "other"
url: "https://github.com/cube-js/cube"
repo: "cube-js/cube"
license: "unknown"
stars: 21854
language: "Rust"
created: "2018-09-16"
updated: "2027-01-01"
forks: 2287
open_issues: 1538
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 605057
archived: false
flags: ["unverified"]
risk_notes: "READMEはCube ClientをMIT、Cube BackendをApache 2.0と記載していますが、リポジトリ全体に適用される単一ライセンスは確認できません。開発モードは認証を無効化し、接続先データへのアクセスやモデル・設定の変更を許す旨がREADMEに明記されています。開発モードをインターネット公開や本番環境で使用しないでください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137603039166951625"]
fetched_at: "2027-01-01T22:30:21.376915+00:00"
---

# Cube Core

## 出来ること

- メトリクス、ディメンション、結合、アクセスルールをコードで定義し、SQL・REST・GraphQL APIとして提供するオープンソースのセマンティックレイヤーです。READMEによると、SQLデータソースに接続でき、BIツール、アプリ、AIエージェントから利用できます。UIは同梱されません。

## 目的・背景

- READMEは、ビジネス指標やロジックを複数の分析ツールで再利用できる独立したレイヤーとしてCube Coreを位置づけています。分析アプリごとのモデル再実装を避け、同じ定義を内部BI、組み込み分析、AIエージェントで使う用途を挙げています。

## 依存関係

- READMEの最短起動例はDockerを使用します。接続するデータソースとして、Snowflake、Databricks、BigQuery、Presto、Amazon Athena、Postgresなどを例示しています。

## 実行条件

- READMEではローカル実行またはDockerによるセルフホストが案内されています。開発モードは認証を迂回するため、READMEはインターネット公開や本番利用を避けるよう明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを用意し、新規プロジェクト用フォルダーでREADME記載の `docker run` を実行します。例ではポート4000と15432を公開し、カレントフォルダーを `/cube/conf` にマウントし、`CUBEJS_DEV_MODE=true` を設定しています。その後、ブラウザーでセットアップを続けます。

## 変更履歴

- 2027-01-01: 初回登録
