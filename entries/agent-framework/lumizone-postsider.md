---
name: "PostSider"
genre: "agent-framework"
url: "https://github.com/lumizone/postsider"
repo: "lumizone/postsider"
license: "AGPL-3.0"
stars: 42
language: "TypeScript"
created: "2026-08-15"
updated: "2026-12-24"
forks: 10
open_issues: 16
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 69558
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:36:06.968033+00:00"
---

# PostSider

## 出来ること

- READMEでは、投稿の作成・承認・予約・公開を一元管理するカレンダー、33種の連携先、REST API、Node.js SDK、MCPサーバーを案内しています。MCP経由で連携チャンネルの一覧、カレンダー確認、下書き作成、承認依頼、メディアアップロード、予約投稿、分析情報の取得ができます。AI機能は任意で、OpenAI APIキーなしでも利用できるとREADMEに記載されています。

## 目的・背景

- 人、チーム、AIエージェント向けのソーシャルメディア管理・投稿予約基盤として公開されています。

## 依存関係

- READMEのDocker Composeによるローカル評価手順ではDockerとDocker Composeが必要です。既定のCompose構成はPostgreSQL、Redis、TemporalとPostSiderのアプリイメージを起動します。

## 実行条件

- README記載の起動手順は `git clone https://github.com/lumizone/postsider.git`、`cd postsider`、`docker compose up -d` です。初回管理者アカウントの作成には `docker exec -it postsider pnpm bootstrap` を実行します。インターネット公開環境には本番向け構成とセルフホスティングガイドを使うようREADMEが案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DockerとDocker Composeを用意し、リポジトリをcloneして `docker compose up -d` を実行します。起動後、コンテナ内で `pnpm bootstrap` を実行して初期管理者アカウントを作成します。

## 変更履歴

- 2026-12-27: 初回登録
