---
name: "Dagu"
genre: "other"
url: "https://github.com/dagucloud/dagu"
repo: "dagucloud/dagu"
stars: 4881
forks: 489
open_issues: 268
size_kb: 294900
language: "Go"
created: "2022-04-22"
updated: "2026-12-21"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:30:16.938550+00:00"
---

# Dagu

## 出来ること

- YAMLで依存関係を持つワークフローを定義し、シェル、Docker、Kubernetes Jobs、SSHの処理を組み合わせる。スケジュール、再試行、実行履歴、ログ、人によるタスクを管理できる。Web UIとMCPサーバーを内蔵する。

## 目的・背景

- 既存のスクリプトや運用手順に依存関係、実行時刻、再試行などを追加するローカルファーストのワークフローエンジン。READMEではオンプレミスや閉域環境での運用も想定している。

## 依存関係

- 公式READMEによると、基本構成に外部DBMSやメッセージブローカーは不要。DockerやKubernetesの処理には対応する実行環境が必要。Dagu自体をDockerで起動する場合、掲載コマンドではホストのDockerデーモンに接続できない。

## 実行条件

- READMEではLinux、macOS、Windowsを対象とする。単一バイナリで動作し、Desktop版はベータ。Helmの分散構成にはReadWriteMany対応StorageClassが必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のHomebrew導入方法は `brew install dagu`。Dockerを使う場合は `docker run --rm -v ~/.dagu:/var/lib/dagu -p 8080:8080 ghcr.io/dagucloud/dagu:latest dagu start-all`。ワークフロー定義例はREADMEから公式Examplesへ進んで参照できる。

## 変更履歴

- 2026-12-22: 初回登録
