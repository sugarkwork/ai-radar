---
name: "Grafana Loki"
genre: "other"
url: "https://github.com/grafana/loki"
repo: "grafana/loki"
license: "AGPL-3.0"
stars: 29703
language: "Go"
created: "2018-04-16"
updated: "2027-01-01"
forks: 4275
open_issues: 1191
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 596084
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139278270948679891"]
fetched_at: "2027-01-02T14:27:32.216432+00:00"
---

# Grafana Loki

## 出来ること

- ログを集約して保存し、クエリできます。ログ本文全体ではなく、ログストリームのラベルをインデックスします。Grafanaでログをクエリ・表示する構成がREADMEに案内されています。

## 目的・背景

- Prometheusに着想を得た、水平スケーラブルで高可用なマルチテナント対応ログ集約システムです。READMEは、ログ本文の全文インデックスを行わず、圧縮したログとメタデータを使う設計を説明しています。

## 依存関係

- READMEが示すログスタックは、収集・送信を担うGrafana Alloy、保存・クエリを担うLoki、クエリ・表示を担うGrafanaで構成されます。READMEではPromtailは機能完成扱いで、ログ収集の今後の開発先はAlloyとされています。

## 実行条件

- ソースからビルドする場合、READMEは最新のGoを必要条件として挙げ、バージョンはMakefileの指定を推奨しています。単一ホストで依存関係なしに実行する例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例：`git clone https://github.com/grafana/loki`、`cd loki`、`go build ./cmd/loki`、`./loki -config.file=./cmd/loki/loki-local-config.yaml`。

## 変更履歴

- 2027-01-02: 初回登録
