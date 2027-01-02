---
name: "RabbitMQ Server"
genre: "other"
url: "https://github.com/rabbitmq/rabbitmq-server"
repo: "rabbitmq/rabbitmq-server"
license: "unknown"
stars: 14028
forks: 4042
open_issues: 268
size_kb: 249030
language: "JavaScript"
created: "2010-09-20"
updated: "2026-12-31"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137571021259710561"]
fetched_at: "2027-01-02T00:31:20.423918+00:00"
---

# RabbitMQ Server

## 出来ること

- 公式READMEによると、RabbitMQは複数のメッセージングおよびストリーミングプロトコルに対応するブローカーです。対応プロトコルとしてAMQP 1.0、AMQP 0-9-1、RabbitMQ Stream Protocol、MQTT 3.1/3.1.1/5.0、STOMP 1.0〜1.2が記載されています。

## 目的・背景

- サービス間でデータを扱うメッセージングやストリーミング基盤として利用できるプロジェクトです。READMEは、複製型でデータ安全性・一貫性を重視するquorum queuesと、永続化・複製され、非破壊的なコンシューマーセマンティクスを持つstreamsの公式資料を案内しています。

## 依存関係

- READMEには対応するErlangバージョンの案内がありますが、添付内容だけでは具体的な依存バージョンは確認できません。

## 実行条件

- READMEは各種プラットフォーム向けのインストールガイド、Kubernetes Cluster Operator、現在サポート中のリリース系列を案内しています。個別環境の要件はリンク先資料で確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから対象環境向けの公式インストールガイドを選び、対応リリース系列とErlangバージョンを確認して導入します。設定、クラスタリング、監視などの手順は公式ドキュメントへのリンクが案内されています。

## 変更履歴

- 2027-01-02: 初回登録
