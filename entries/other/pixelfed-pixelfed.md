---
name: "Pixelfed"
genre: "other"
url: "https://github.com/pixelfed/pixelfed"
repo: "pixelfed/pixelfed"
license: "AGPL-3.0"
language: "PHP"
created: "2018-04-17"
updated: "2027-01-01"
archived: false
stars: 7187
forks: 920
open_issues: 149
size_kb: 95686
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137656333403050238"]
fetched_at: "2027-01-01T21:42:40.190894+00:00"
---

# Pixelfed

## 出来ること

- 写真共有のフィード、Discover、Stories、Collections、Groups、ポートフォリオとプロフィールレイアウト、ダイレクトメッセージ、写真のカメラ情報とContent Credentials、Instagram投稿のインポートに対応。Webアプリ、公式iOS・Androidアプリがあり、fediverse上のユーザーともフォローし合えるとREADMEに記載されています。

## 目的・背景

- 広告と第三者トラッキングのない、時系列順のフィードを備えたオープンソースの写真共有サービスとして紹介されています。

## 依存関係

- READMEの要件はPHP 8.5推奨（PHP 8.4は2026年12月31日までサポート、PHP 8.6もサポート）、MySQL 8+またはMariaDB 11+、PostgreSQL 14+はベストエフォート、NodeJS 24+、FFmpeg 9.0+です。Docker Composeを推奨しています。

## 実行条件

- Docker Composeでの導入手順が案内されています。`.env`にアプリキー、ドメイン、データベースパスワード、メール設定を行い、データベースとRedisを先に起動してから全サービスを起動します。Dockerなしでの実行方法は公式ドキュメントを参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして作業ディレクトリへ移動し、READMEに記載された所有者設定を行って`.env.docker.example`から`.env`を作成します。`.env`を設定後、`docker compose build`、`docker compose up -d db redis`を実行し、初回起動で約30秒待ってから`docker compose up -d`を実行します。サーバーキーと管理者アカウントの作成は公式Docker Composeガイドに従います。

## 変更履歴

- 2027-01-01: 初回登録
