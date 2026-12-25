---
name: "Grafana Alloy"
genre: "other"
url: "https://github.com/grafana/alloy"
flags: ["unverified"]
risk_notes: "READMEには具体的なOS要件、最低リソース要件、依存パッケージの一覧は記載されていない。"
repo: "grafana/alloy"
stars: 3802
forks: 822
open_issues: 1168
size_kb: 174246
language: "Go"
created: "2024-02-28"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136138079618408911"]
fetched_at: "2026-12-25T05:21:04.875629+00:00"
---

# Grafana Alloy

## 出来ること

- OpenTelemetry Collectorを基盤に、メトリクス、ログ、トレース、プロファイルを扱う。Prometheusのパイプライン、設定の集中管理、クラスタによるワークロード分散、パイプラインの可視化とデバッグをサポートする。

## 目的・背景

- 複数のテレメトリ基盤を接続し、収集から転送までを設定可能にする。READMEではOpenTelemetry、Prometheus、Grafana Loki、Grafana Pyroscopeとの統合を挙げている。

## 依存関係

- OpenTelemetry Collectorのディストリビューションで、複数のCollectorコンポーネントを含む。個別の外部接続先は使用するパイプラインの設定による。

## 実行条件

- 設定にはAlloyの式ベースの構文を使用する。READMEの例ではOTLP gRPC受信先を127.0.0.1:4317に設定し、転送先にmy-otlp-grpc-server:4317を指定している。利用環境に合わせて転送先を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式インストール手順（https://grafana.com/docs/alloy/latest/get-started/install/）を参照する。2. READMEの例を基にotelcol.receiver.otlp、otelcol.processor.batch、otelcol.exporter.otlpを設定する。3. metrics、logs、tracesの出力をバッチ処理経由でエクスポーターにつなぎ、転送先を指定する。4. 起動方法は公式Getting started（https://grafana.com/docs/alloy/latest/get-started/）を参照する。

## 変更履歴

- 2026-12-25: 初回登録
