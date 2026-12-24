---
name: "Docker Compose"
genre: "other"
url: "https://github.com/docker/compose"
repo: "docker/compose"
license: "Apache-2.0"
stars: 39411
language: "Go"
created: "2013-12-09"
updated: "2026-12-24"
forks: 5945
open_issues: 91
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31280
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、利用に必要なDockerのバージョンや詳細な実行要件は確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136092551257997778"]
fetched_at: "2026-12-24T16:20:40.217709+00:00"
---

# Docker Compose

## 出来ること

- Composeファイルで1つ以上のコンテナの構成を定義し、`docker compose up`でアプリケーションをまとめて作成・起動できます。

## 目的・背景

- READMEでは、Docker上の複数コンテナアプリケーションをCompose file formatで定義して実行するツールと説明されています。

## 依存関係

- READMEはDockerfileと`compose.yaml`を使う手順を示しています。必要なDockerのバージョンや追加依存関係は記載されていません。

## 実行条件

- WindowsとmacOSではDocker Desktopに含まれます。Linuxでは公式リリースページのバイナリをCLIプラグイン用ディレクトリへ配置する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Dockerfileでアプリケーション環境を定義する。2. `compose.yaml`でサービスを定義する。3. `docker compose up`を実行する。READMEの例では`web`サービスをビルドしてポートとボリュームを設定し、`redis`サービスを指定しています。

## 変更履歴

- 2026-12-24: 初回登録
