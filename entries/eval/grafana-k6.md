---
name: "Grafana k6"
genre: "eval"
url: "https://github.com/grafana/k6"
repo: "grafana/k6"
license: "AGPL-3.0"
stars: 32627
language: "Go"
created: "2016-03-21"
updated: "2026-12-26"
forks: 1790
open_issues: 756
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 89830
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136865371554754908"]
fetched_at: "2026-12-27T03:12:33.832957+00:00"
---

# Grafana k6

## 出来ること

- スクリプトで負荷テストを作成・実行できる。READMEではHTTP、WebSockets、gRPC、Browserなどのプロトコル対応、仮想ユーザー数などの負荷設定、しきい値による検査、結果の出力を案内している。

## 目的・背景

- READMEはk6を開発者やテスター向けの負荷テストツールとして説明し、テストをコードとして再利用・バージョン管理し、CIに組み込めることを特徴として挙げている。

## 依存関係

- READMEに明記された依存関係は確認できない。

## 実行条件

- READMEにはCLIでスクリプトを実行できるとある。具体的なOSや実行環境の要件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JavaScriptでk6/httpからHTTPリクエストを送り、optionsにstagesやthresholdsを設定する。READMEの例はquickpizza.grafana.comへのGET、応答ステータスのcheck、sleep(1)を含む。スクリプトはCLI、CI、またはKubernetesクラスターで実行できるとREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
