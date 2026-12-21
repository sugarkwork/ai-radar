---
name: "IntentKit"
genre: "agent-framework"
url: "https://github.com/crestalnetwork/intentkit"
repo: "crestalnetwork/intentkit"
license: "MIT"
stars: 6509
language: "Go"
created: "2024-12-09"
updated: "2026-12-14"
forks: 720
open_issues: 107
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 23182
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順は独立した環境で動作確認していない。ローカルAPIには認証がなく、公開ポートをloopbackに限定するようREADMEが案内している。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134758244652556502"]
fetched_at: "2026-12-21T05:56:07.675777+00:00"
---

# IntentKit

## 出来ること

- 公式READMEによると、IntentKitはAIエージェントを実行するGoサーバーで、チャット、ツール呼び出し、エージェント間の協働、定期実行を扱う。HTTP、エージェント実行、保守処理、Telegram・WeChat・Slack・Lark連携に対応し、PostgreSQLにアプリケーション状態を保存、Redisでレプリカ間を調整し、S3互換ストレージにファイルを保存する。

## 目的・背景

- READMEは、ローカル利用、単一サーバーへのデプロイ、v4へのアップグレード、チーム向け運用、ログ・トレース・ランタイムメトリクスの出力方法を案内している。

## 依存関係

- README記載では、PostgreSQL、Redis、S3互換ストレージを利用する。ローカル実行はDocker Composeを使用し、モデルプロバイダーのキーを.envに設定する。単一サーバーへのデプロイにはDocker Compose 2.24以降が必要。

## 実行条件

- READMEでは、ローカル起動にリポジトリルートでの.env設定とDocker Composeを案内している。ローカルAPIは認証なしのため、公開ポートをloopbackに限定する。単一サーバー構成にはDNS名と80・443番ポートが利用できるサーバーが必要で、CaddyがUI、API、静的ファイルをBasic Authで保護する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルではリポジトリルートで `cp .env.example .env` を実行し、`.env` にモデルプロバイダーのキー（例: `OPENROUTER_API_KEY`）を設定して `chmod 600 .env` を実行する。その後 `docker compose up -d --build --wait` で起動する。停止は `docker compose down`。単一サーバーでは `cp .env.example deployment/.env` の後に `cd deployment`、`chmod 600 .env`、`openssl rand -base64 32` を実行し、生成キーを使って `ENCRYPTION_KEYS` を `k1:` に続けて設定する。`APP_DOMAIN`、`TLS_EMAIL`、`BASIC_AUTH_USER`、`BASIC_AUTH_PASSWORD` とモデルプロバイダーも設定し、`docker compose -p intentkit4 up -d --wait` で起動する。暗号化キーは別途バックアップするようREADMEが案内している。

## 変更履歴

- 2026-12-21: 初回登録
