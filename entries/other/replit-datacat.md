---
name: "DataCat"
genre: "other"
url: "https://github.com/replit/datacat"
repo: "replit/datacat"
license: "Apache-2.0"
stars: 759
language: "TypeScript"
created: "2026-11-17"
updated: "2026-12-17"
forks: 73
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1463
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124778730211934439"]
fetched_at: "2026-12-27T09:49:58.082220+00:00"
---

# DataCat

## 出来ること

- メトリクスの探索・数式・ダッシュボード・ホストマップ、検索可能なログ・ライブテール・トレース相関、APMのサービス一覧・トレース表示・ウォーターフォール、メトリクス/ログ/トレースの監視とWebhookまたはSlack通知を備えるとREADMEに記載されています。データは自前のインフラに保存し、PostgreSQLを使用します。テレメトリ保存先にClickHouseを選択できる旨も記載されています。

## 目的・背景

- READMEはDataCatを、メトリクス、ログ、分散トレース、ダッシュボード、インフラ情報、アラートをまとめるセルフホスト型オブザーバビリティとして説明しています。ホスト型アカウントや外部サービスは不要としています。

## 依存関係

- Docker Composeでの起動にはDocker Engine（Compose plugin）、Git、OpenSSLが必要です。ソースから実行する場合はNode.js 22.15以上、pnpm 10.11.0、PostgreSQL 14以上が必要とREADMEに記載されています。エージェントのビルドにはGo 1.26.11以上が必要です。

## 実行条件

- READMEのDocker Compose手順は、リポジトリをcloneし、`.env.example`を`.env`へコピー、PostgreSQLパスワードとセッション秘密鍵を生成して設定し、`downloads/`を作成して`docker compose up -d --build`を実行する流れです。起動後は管理者アカウントと組織を作成し、セットアップトークンをサーバーログから取得します。外部からエージェントを導入する場合、招待前または導入前に`PUBLIC_URL`へ到達可能なHTTPSオリジンを設定するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```sh
git clone https://github.com/replit/datacat
cd datacat
cp .env.example .env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 24)/" .env
sed -i "s/^SESSION_SECRET=.*/SESSION_SECRET=$(openssl rand -hex 32)/" .env
chmod 600 .env
mkdir -p downloads
docker compose up -d --build
```
README記載の起動手順です。

## 変更履歴

- 2026-12-27: 初回登録
