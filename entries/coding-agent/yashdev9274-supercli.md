---
name: "Nova / Supercode"
genre: "coding-agent"
url: "https://github.com/yashdev9274/supercli"
repo: "yashdev9274/supercli"
license: "MIT"
stars: 265
language: "TypeScript"
created: "2026-01-04"
updated: "2026-12-13"
forks: 51
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 71218
archived: false
flags: ["unverified"]
risk_notes: "READMEのクイックスタートはGit、Bun 1.2+、ローカルDB用Docker Desktopを前提とし、環境変数設定とPostgreSQL起動を含む。個別環境での実用性・再現性は未確認。READMEには機能の説明があるが、独立した性能評価は確認していない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121488401471852564"]
fetched_at: "2026-12-13T22:25:09.538294+00:00"
---

# Nova / Supercode

## 出来ること

- 公式READMEはNovaをAIエンジニアリングワークスペースと説明し、コーディングエージェントCLI、リポジトリの調査・変更、差分やプルリクエストのレビュー、接続アプリの利用を挙げている。機能の説明はREADME記載に基づき、独立した評価ではない。

## 目的・背景

- READMEでは、エージェントとの会話から変更の確認、レビューまでをまとめ、作業の文脈を保つためのワークスペースとして説明している。

## 依存関係

- クイックスタート記載の前提はGit、Bun 1.2以降、ローカルDB用Docker Desktop。起動例はPostgreSQLをDocker Composeで開始する。

## 実行条件

- READMEの構成ではBunとTurborepoを使うモノレポ。CLIはBun製で、OpenRouter、Anthropic、Googleのモデルプロバイダーをサポートすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/yashdev9274/supercli.git`、`cd supercli`、`bun install`、`cp apps/web/.env.example apps/web/.env.local`、`docker compose up -d`、`bun run db:migrate`、`bun run dev:web`。インストール時のクライアント生成に失敗する場合は `bun run db:generate:all` を実行するよう記載されている。

## 変更履歴

- 2026-12-13: 初回登録
