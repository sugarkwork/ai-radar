---
name: "Apache Iceberg"
genre: "other"
url: "https://github.com/apache/iceberg"
repo: "apache/iceberg"
license: "Apache-2.0"
stars: 9522
language: "Java"
created: "2018-11-19"
updated: "2026-12-24"
forks: 3791
open_issues: 1067
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 121371
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135769400087392262"]
fetched_at: "2026-12-24T05:16:52.909417+00:00"
---

# Apache Iceberg

## 出来ること

- 大規模な分析テーブル向けの高性能フォーマットを提供します。READMEによると、Spark、Trino、Flink、Presto、Hive、Impalaなどのエンジンが同じテーブルを同時に扱えます。

## 目的・背景

- 大規模データでSQLテーブルの信頼性とシンプルさを実現し、複数の処理エンジンから安全に利用できるようにすることを目的として説明されています。

## 依存関係

- Java実装のビルドにはGradleとJava 17または21が必要です。処理エンジンが依存するモジュールとしてREADMEはiceberg-coreを挙げています。

## 実行条件

- READMEに記載されたビルド条件はJava 17または21とGradleです。テスト実行にはDockerが必要です。各エンジンとの互換性はMulti-Engine Supportの資料を参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのビルド手順は`./gradlew build`です。テストを省略する場合は`./gradlew build -x test -x integrationTest`を実行します。

## 変更履歴

- 2026-12-24: 初回登録
