---
name: "Apache Pulsar"
genre: "other"
url: "https://github.com/apache/pulsar"
repo: "apache/pulsar"
stars: 15431
forks: 3833
open_issues: 1706
size_kb: 320545
language: "Java"
created: "2016-06-28"
updated: "2027-01-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137571021259710561"]
fetched_at: "2027-01-02T00:31:09.121939+00:00"
---

# Apache Pulsar

## 出来ること

- 公式READMEでは、Apache Pulsarを分散型pub-subメッセージング基盤と説明している。主な機能として、複数テナント、認証・認可、クォータ、Geo replication、パーティショントピックの透過的な処理、メッセージの透過的なバッチ処理、REST APIによるプロビジョニング・管理・統計を挙げている。

## 目的・背景

- サービス間でデータを移動するためのメッセージング基盤の候補。X投稿はPulsarを含む4つのオープンソースのメッセージング／ストリーミングプロジェクトを紹介している。

## 依存関係

- ビルド要件としてJDKとzipを記載。Gradle Wrapperが含まれ、別途GradleをインストールせずにビルドできるとREADMEにある。

## 実行条件

- Java要件はPulsarのバージョンとコンポーネントにより異なる。READMEでは4.1以降およびmasterのBroker、Functions/IOはJava 21、CLIとJava ClientはJava 17または21と記載。DockerイメージのJavaランタイムは21。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載のJDK要件を満たしたうえで、Linux/macOSでは `./gradlew assemble`、Windowsでは `gradlew.bat` を使ってビルドする。スタンドアロンサービスの起動例は `bin/pulsar standalone`。

## 変更履歴

- 2027-01-02: 初回登録
