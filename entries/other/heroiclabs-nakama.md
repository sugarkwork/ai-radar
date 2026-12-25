---
name: "Nakama"
genre: "other"
url: "https://github.com/heroiclabs/nakama"
repo: "heroiclabs/nakama"
license: "Apache-2.0"
language: "Go"
created: "2017-01-13"
updated: "2026-12-19"
forks: 1567
open_issues: 128
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 50
size_kb: 165178
archived: false
stars: 13948
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136571435099271577"]
fetched_at: "2026-12-25T22:20:06.024936+00:00"
---

# Nakama

## 出来ること

- ゲームやアプリ向けのサーバー機能を提供します。READMEには、ユーザー認証、ユーザーデータ保存、フレンドやグループ、チャット、リアルタイム／ターン制マルチプレイヤー、ランキング、トーナメント、パーティー、購入検証、通知、マッチメイカー、ダッシュボード、メトリクスが記載されています。サーバーの拡張ロジックはLua、TypeScript/JavaScript、Goで記述できます。

## 目的・背景

- ゲームやアプリのバックエンドを構築するためのサーバーです。READMEは、ローカル開発での起動とクラウド等へのデプロイを案内しています。

## 依存関係

- データベースとしてCockroachDBまたはPostgres wire-compatibleなサーバーが必要です。Dockerを使う場合はDockerと起動済みdaemonが必要です。

## 実行条件

- Docker Composeでサーバーとデータベースを起動する方法、または対象プラットフォームのサーバーバイナリとデータベースを用意してマイグレーション後に起動する方法がREADMEに記載されています。ソースビルドにはモダンなGo toolchainを推奨し、依存関係はvendorされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う場合はDockerをセットアップしてdaemonを起動し、プロジェクト用のdocker-compose.ymlを用意して `docker-compose -f ./docker-compose.yml up` を実行します。バイナリの場合はサーバーとデータベースを用意し、`nakama migrate up --database.address "root@127.0.0.1:26257"` の後、`nakama --database.address "root@127.0.0.1:26257"` を実行します。

## 変更履歴

- 2026-12-25: 初回登録
