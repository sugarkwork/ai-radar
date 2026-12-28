---
name: "Kan"
genre: "other"
url: "https://github.com/kanbn/kan"
repo: "kanbn/kan"
license: "AGPL-3.0"
stars: 6170
language: "TypeScript"
created: "2023-10-27"
updated: "2026-12-23"
forks: 590
open_issues: 135
commits_30d: 87
commit_cadence: "daily"
commits_90d: 100
size_kb: 84498
archived: false
flags: ["unverified"]
risk_notes: "投稿者はDockerで「数分で起動」と述べているが、READMEは所要時間を保証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xGky/status/2130470735600918575"]
fetched_at: "2026-12-28T22:09:23.899279+00:00"
---

# Kan

## 出来ること

- ボードの閲覧・編集権限管理、ワークスペースメンバーとの協業、Trelloボードのインポート、ラベルとフィルター、コメント、カード変更履歴、ボードテンプレートを備えるとREADMEに記載。

## 目的・背景

- READMEでは、Trelloに代わるオープンソースのプロジェクト管理ツールとして紹介されている。

## 依存関係

- Docker Compose構成ではPostgreSQLとWebサービスを起動し、マイグレーションも実行するとREADMEに記載。環境変数として少なくともPostgreSQL接続URL、インストール先のベースURL、認証用シークレットが必要。

## 実行条件

- セルフホストには`.env`の作成と環境変数の設定が必要。READMEの手順はリポジトリ付属の`docker-compose.yml`を使い、`docker compose up -d`を実行する。アプリは設定した`WEB_PORT`のポートで利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env`を作成し、必要な環境変数を設定する。2. リポジトリ付属の`docker-compose.yml`を使う。3. `docker compose up -d`を実行する。READMEではこの構成がPostgreSQLの準備、マイグレーション、Webサービスの起動を行うと説明している。

## 変更履歴

- 2026-12-28: 初回登録
