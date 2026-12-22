---
name: "OpenTelemetry Collector"
genre: "other"
url: "https://github.com/open-telemetry/opentelemetry-collector"
repo: "open-telemetry/opentelemetry-collector"
license: "Apache-2.0"
stars: 7915
language: "Go"
created: "2019-05-09"
updated: "2026-12-22"
forks: 2433
open_issues: 754
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 123269
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135409277150105915"]
fetched_at: "2026-12-22T23:13:28.152166+00:00"
---

# OpenTelemetry Collector

## 出来ること

- テレメトリーデータを受信、処理、エクスポートするベンダー非依存の実装です。トレース、メトリクス、ログを扱い、JaegerやPrometheusなどのオープンソース形式を複数のバックエンドへ送る用途をREADMEが説明しています。

## 目的・背景

- 複数のエージェントやCollectorを運用・保守する必要を減らし、単一のコードベースをエージェントまたはCollectorとして展開できることを目標にしています。

## 依存関係

- READMEから具体的な依存パッケージ一覧は確認できません。

## 実行条件

- ライブラリとして使う場合、サポート対象はGoチームが定める現行のサポート対象マイナーバージョンに追従します。公式ディストリビューションのバイナリは最新のGoマイナーバージョン系列でビルドされるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは導入手順として公式のGetting Startedを案内しています。Collectorの設定、配布物の選択、起動コマンドは同ページで確認してください。

## 変更履歴

- 2026-12-22: 初回登録
