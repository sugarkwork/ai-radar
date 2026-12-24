---
name: "SigNoz"
genre: "other"
url: "https://github.com/SigNoz/signoz"
flags: ["unverified"]
risk_notes: "提供されたREADMEではリポジトリのライセンスを確認できません。Cloud・EnterpriseとCommunity Self-Hostedの提供形態があり、機能や利用条件はプランによって異なる可能性があります。 GitHub APIでライセンスを確認できていません。"
repo: "SigNoz/signoz"
stars: 32894
forks: 2679
open_issues: 1722
size_kb: 141527
language: "TypeScript"
created: "2021-01-03"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135754552800366712"]
fetched_at: "2026-12-24T05:28:50.908227+00:00"
---

# SigNoz

## 出来ること

- 公式READMEでは、OpenTelemetryを基盤とし、ログ、メトリクス、トレース、アラート、ダッシュボードをまとめて扱うプラットフォームと説明されています。APM、ログ検索・集約、メトリクスとダッシュボード、Kubernetesやホストの監視、分散トレーシングなどが挙げられています。

## 目的・背景

- アプリケーションやインフラのテレメトリを関連付け、サービスの遅延やエラーなどの調査に使うことを想定したツールです。デバッグを速めるという効果はREADMEでのプロジェクト側の説明で、独立した実測結果ではありません。

## 依存関係

- READMEではOpenTelemetryを基盤とすること、およびデータ送信にOpenTelemetry、Prometheus、言語SDK、各種インテグレーションを利用できることが説明されています。必須依存関係の詳細は提供されたREADME抜粋では確認できません。

## 実行条件

- Community版は利用者のインフラで動かす形態として案内され、Docker、Kubernetes、Linuxでのデプロイ方法が示されています。各方式の具体的な要件や対応バージョンはREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストする場合は、公式READMEのGetting startedにあるFoundry、Docker、Kubernetes、Linuxのいずれかの導入案内を選び、導入後にInstrumentationまたはIntegrationsの案内に従ってデータを送信します。具体的なコマンドや設定手順は提供されたREADME抜粋には含まれていません。

## 変更履歴

- 2026-12-24: 初回登録
