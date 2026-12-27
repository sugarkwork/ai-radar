---
name: "Cloudflare MCP Server"
genre: "mcp-server"
url: "https://github.com/cloudflare/mcp-server-cloudflare"
repo: "cloudflare/mcp-server-cloudflare"
license: "Apache-2.0"
stars: 4558
language: "TypeScript"
created: "2024-11-27"
updated: "2026-12-21"
forks: 597
open_issues: 68
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 5419
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「20 MCP servers」や各サーバーの機能説明は、このリポジトリのREADMEでは確認できません。このリポジトリが説明するのはCloudflare向けサーバー群で、複数の旧サーバーはdeprecatedとされています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131276901343740025"]
fetched_at: "2026-12-27T20:35:35.077261+00:00"
---

# Cloudflare MCP Server

## 出来ること

- Cloudflareの製品領域ごとのMCPサーバーをMCPクライアントに接続し、アカウント設定の読み取り、情報処理、データに基づく提案や変更を行えるとREADMEは説明しています。用途に応じて、広いAPIアクセス向けのCloudflare API MCP Serverと、特定製品向けの型付きツールを提供するドメイン別サーバーを選べます。

## 目的・背景

- Cloudflareサービスを自然言語で扱うためのMCPサーバー群です。READMEは、広範なAPIをコード実行経由で使う場合は別リポジトリのCloudflare API MCP Serverを推奨し、特定領域で目的別のツールを使う場合にこのリポジトリのサーバーを案内しています。

## 依存関係

- READMEに記載された接続条件は、リモートサーバーに対応したMCPクライアントです。OpenAI Responses APIから利用する例では、対象サーバーに必要なスコープを持つCloudflare APIトークンが必要とされています。

## 実行条件

- README記載のサーバーURLへ、リモートサーバー対応MCPクライアントから接続します。各サーバーは`/mcp`のstateless Streamable HTTP handlerを提供し、旧`/sse` URLは410 Goneを返すと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの一覧から利用するCloudflare MCPサーバーのURLを選びます。広いAPIアクセスには`https://mcp.cloudflare.com/mcp`、製品領域別の用途には一覧のドメイン別サーバーを選択します。2. リモートサーバー対応MCPクライアントにURLを設定して接続します。OpenAI Responses APIで使う場合は、対象サーバーに必要なスコープを持つCloudflare APIトークンを用意します。

## 変更履歴

- 2026-12-27: 初回登録
