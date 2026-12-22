---
name: "AI-IAM"
genre: "other"
url: "https://github.com/huizhi-ai/AI-IAM"
repo: "huizhi-ai/AI-IAM"
stars: 911
forks: 40
open_issues: 13
size_kb: 2334
language: "Java"
created: "2026-12-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:01:39.892587+00:00"
---

# AI-IAM

## 出来ること

- READMEによると、マルチテナントRBAC、エージェント専用キー、OAuth 2.0のトークン交換、APISIXのforward-auth、MCPツールの権限絞り込みと呼び出し監査を提供する。

## 目的・背景

- 人間のログインセッションとAIエージェントの権限境界を分離し、対象サービスごとに権限を制限するための自己ホスト型IAM。

## 依存関係

- README記載の構成はJava 17、Spring Boot 3.5、PostgreSQL、Flyway、Vue 3、Apache APISIX。フル構成のPoCではLiteLLMも使用。

## 実行条件

- READMEの前提条件はDocker（PostgreSQL 15）、Java 17以上、Node.js 20以上。ローカル起動例ではAPIが8010、管理画面が8011、MCPゲートウェイが8092。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、AI-IAMへ移動する。`make dev-api` でAPIを起動。別ターミナルで必要に応じて `make seed`、管理画面は `make dev-web`、MCPは `make dev-mcp`。全体のPoCは `make poc`。

## 変更履歴

- 2026-12-22: 初回登録
