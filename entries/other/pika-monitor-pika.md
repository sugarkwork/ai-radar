---
name: "Pika"
genre: "other"
url: "https://github.com/pika-monitor/pika"
flags: ["unverified"]
risk_notes: "READMEには初期管理者認証情報が掲載されている。公開前に管理者パスワードとJWT秘密鍵を変更するよう指示されている。"
repo: "pika-monitor/pika"
stars: 698
forks: 88
open_issues: 4
size_kb: 9157
language: "Go"
created: "2025-11-10"
updated: "2026-12-13"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 24
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123453245469139298"]
fetched_at: "2026-12-25T04:41:22.431624+00:00"
---

# Pika

## 出来ること

- READMEによると、CPU・メモリ・ディスク・ネットワーク・GPU・温度のリアルタイム表示と履歴確認ができる。HTTP(S)・TCP・ICMPのサービスチェック、証明書期限の検出、Linuxの改ざん監視・セキュリティ監査も提供する。

## 目的・背景

- 複数のサーバーやVPSの状態をまとめて確認する用途の監視システム。プローブがWebSocketでメトリクスを送信し、時系列データをVictoriaMetrics、業務データをPostgreSQLまたはSQLiteに保存する構成とREADMEは説明している。

## 依存関係

- Docker 20.10以上、Docker Compose 1.29以上またはCompose v2が必要。データベース構成はSQLiteまたはPostgreSQLを選択できる。

## 実行条件

- READMEのCompose手順では設定ファイルのJWT秘密鍵と管理者パスワードを変更する。PostgreSQL構成ではDBパスワードも変更する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SQLite構成では公式リポジトリの docker-compose.sqlite.yml と config.sqlite.yaml を取得し、後者を config.yaml として保存する。認証設定を編集後、docker compose -f docker-compose.sqlite.yml up -d を実行する。

## 変更履歴

- 2026-12-25: 初回登録
