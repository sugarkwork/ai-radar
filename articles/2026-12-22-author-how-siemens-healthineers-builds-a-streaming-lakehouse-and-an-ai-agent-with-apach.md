---
name: "How Siemens Healthineers Builds a Streaming Lakehouse and an AI Agent With Apache Kafka, Flink and Fluss"
genre: "article"
url: "https://www.kai-waehner.de/blog/2026/12/22/streaming-lakehouse-siemens-healthineers-kafka-flink-fluss/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "Project Riverの構成・効果は著者がイベントでの発表内容として記述したもので、この確認ではSiemens Healthineersによる独立した公開資料や実機検証を確認していない。記載の手順の実用性・再現性は未確認（unverified）。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/stretchcloud/status/2135348376384491986"]
fetched_at: "2026-12-23T05:44:13.174800+00:00"
---

# How Siemens Healthineers Builds a Streaming Lakehouse and an AI Agent With Apache Kafka, Flink and Fluss

## テーマ

- Siemens HealthineersのProject Riverを例に、Apache Kafka、Apache Flink CDC、Apache Fluss、Apache Icebergを組み合わせ、業務システムやセンサーのデータをライブテーブルで扱い、運用画面・分析・AIエージェントへ提供するストリーミングレイクハウス構成を紹介する記事。

## 著者の主張

- 著者の説明では、Kafkaをイベント連携の基盤として維持しつつ、データベース変更はFlink CDCからKafkaトピックを経由せずFlussへ書き込み、Flussの主キー・ライブテーブルから現在状態を参照する。FlussはデータをIcebergへ階層化し、著者は同じデータを運用系と分析系で利用できる構成だと述べる。Riverエージェントの流れとして、質問と会話履歴の受け取り、業務定義の取得、読み取り専用ツールによるFluss参照、LLMによる回答作成、回答中の数値を当該ターンで取得した結果と照合する手順を記載。これらのProject Riverの構成・運用に関する記述は著者による発表内容の紹介であり、独立した実測結果として扱わない。

## 裏取り・注意点

- Apache Software Foundationの資料でApache Flussが2026-08-06にTop-Level Projectとなったこと、Flink等の計算エンジンおよびIceberg等のレイクハウス形式との統合が説明されていることを確認。Apache Fluss公式資料も、Flussのテーブル、主キー参照、ストリームとレイクの連携を説明している。これらはFlussの一般的な機能説明を裏付けるが、Project Riverの導入・性能・エージェント回答の正確さを独立に証明するものではない。記事自身もFlussの若さ、コネクタ基盤の不在、運用者・ツールエコシステムの小ささを制約として挙げている。構成を再現するための完全な設定値や実行可能な手順一式は記事中に揃っておらず、実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kai Waehner本人の記事（公開日: 2026-12-22）: https://www.kai-waehner.de/blog/2026/12/22/streaming-lakehouse-siemens-healthineers-kafka-flink-fluss/
Apache Software Foundation「The Apache Software Foundation Announces New Top-Level Projects」: https://news.apache.org/foundation/entry/the-apache-software-foundation-announces-new-top-level-projects-5
Apache Fluss公式「Streamhouse and Lakestream」: https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/
Apache Fluss公式「The Streamhouse And Lakestream With Apache Fluss」: https://fluss.apache.org/blog/streamhouse-lakestream-fluss/
Apache Fluss公式「How JD.com Built a Lakestream with Apache Fluss and Apache Hudi」（別事例。この記事のProject Riverの裏付けとしては使用していない）: https://fluss.apache.org/blog/how-jd-built-a-lakestream-with-fluss-and-hudi/

## 変更履歴

- 2026-12-23: 初回登録
