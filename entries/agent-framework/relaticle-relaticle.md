---
name: "Relaticle"
genre: "agent-framework"
url: "https://github.com/relaticle/relaticle"
repo: "relaticle/relaticle"
flags: ["unverified"]
risk_notes: "READMEでは英語・ドイツ語・スペイン語・フランス語で提供するとしています。日本語対応は確認できません。"
stars: 1955
forks: 245
open_issues: 29
size_kb: 184024
language: "PHP"
created: "2024-09-25"
updated: "2026-12-03"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/xiaoanlab/status/2119953182784671770"]
fetched_at: "2026-12-03T15:15:24.437905+00:00"
---

# Relaticle

## 出来ること

- セルフホスト型CRMとして、MCPサーバーとREST APIを通じてAIエージェントからCRMデータの読み取り・書き込み・分析ができます。カスタムフィールド、複数ワークスペースの分離、ロールベースの権限を備えるとREADMEに記載されています。

## 目的・背景

- 営業チームを持たず、対象企業のリストに対して営業する利用者向けとして紹介されています。

## 依存関係

- Docker構成はアプリ、キューワーカー、スケジューラー、WebSocketサーバー、PostgreSQL、Redisの6コンテナです。ソースからの実行要件としてPHP 8.5以上、PostgreSQL 17以上、Composer 2、Node.js 22が記載されています。Redisは開発時には任意です。

## 実行条件

- セルフホストでDockerを使う場合、Docker Compose、APP_KEY、DB_PASSWORD、APP_URLの設定が必要です。MCP接続ではStreamable HTTPとOAuth 2.1または個人アクセストークンを使い、接続ごとに1ワークスペースを使用すると記載されています。

対応言語: READMEが列挙するUI言語は英語、ドイツ語、スペイン語、フランス語。（出典: https://github.com/relaticle/relaticle）
日本語対応: READMEが列挙する提供言語に日本語は含まれていません。日本語対応の有無はこの記述だけでは確定できません。（出典: https://github.com/relaticle/relaticle）

## 最短手順

- README記載のDocker手順は、compose.ymlを取得し、アプリケーションキーを生成して.envにAPP_KEY・DB_PASSWORD・APP_URLを設定し、`docker compose up -d`を実行した後、`docker compose exec app php artisan make:filament-user`で管理者アカウントを作成します。

## 変更履歴

- 2026-12-04: 初回登録
