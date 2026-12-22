---
name: "NewsNow"
genre: "other"
url: "https://github.com/newsnext/newsnow"
repo: "newsnext/newsnow"
license: "MIT"
language: "TypeScript"
stars: 22787
created: "2024-09-23"
updated: "2026-11-27"
forks: 6222
open_issues: 141
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6283
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/lwssfxhj/status/2134893630045446362"]
fetched_at: "2026-12-21T08:15:32.787389+00:00"
---

# NewsNow

## 出来ること

- READMEによると、複数のニュースソースの注目ニュースを閲覧できる。MCPサーバーの設定例もある。既定キャッシュは30分で、ログインユーザーは強制更新できると説明されている。実用性・再現性は未確認（unverified）。

## 目的・背景

- 注目ニュースの確認や、MCP経由でニュースを参照する用途に使える。投稿が提案するアカウント別の話題選別や自動企画生成について、READMEに具体的な実装手順はない。

## 依存関係

- 開発にはNode.js 20以上とpnpmを使用する。MCP設定例ではnpxを使用する。ログイン連携を構成する場合はGitHub Appの認証情報が必要。

## 実行条件

- 基本デプロイはログイン・キャッシュなし。Docker Composeによる起動手順もある。READMEはCloudflare D1を推奨している。OSの指定は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境ではプロジェクト直下で `corepack enable`、`pnpm i`、`pnpm dev` を順に実行する。Dockerではプロジェクト直下で `docker compose up`。MCP利用時はREADMEの `mcpServers.newsnow` 設定例を参照し、必要なら `BASE_URL` を自分の配信先に変更する。

## 変更履歴

- 2026-12-22: 初回登録
