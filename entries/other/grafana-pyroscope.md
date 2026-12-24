---
name: "Grafana Pyroscope"
genre: "other"
url: "https://github.com/grafana/pyroscope"
repo: "grafana/pyroscope"
stars: 11773
forks: 853
open_issues: 385
size_kb: 256884
language: "Go"
created: "2020-12-31"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 88
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135754552800366712"]
fetched_at: "2026-12-24T05:28:42.431178+00:00"
---

# Grafana Pyroscope

## 出来ること

- アプリケーションのプロファイルを収集・保存・検索し、Grafana Profiles Drilldownで可視化・分析する。READMEはCPU、メモリ、I/Oのボトルネック調査を用途として挙げている。

## 目的・背景

- アプリケーションのリソース使用状況や性能上のボトルネックを調査するための継続的プロファイリング基盤。

## 依存関係

- プロファイルの送信にはPyroscope SDK、Grafana Alloy、またはOpenTelemetry互換の送信元を利用できる。プロファイルの可視化にはGrafana Profiles Drilldownを利用する。

## 実行条件

- README記載のローカル起動方法はDocker、macOS/Linux向けHomebrew、またはOS・アーキテクチャに対応したリリースバイナリ。サーバーはポート4040で待ち受ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerでは `docker run -it -p 4040:4040 grafana/pyroscope` を実行してサーバーを起動する。プロファイルを送信元から送り、Grafana Profiles Drilldownで確認する。

## 変更履歴

- 2026-12-24: 初回登録
