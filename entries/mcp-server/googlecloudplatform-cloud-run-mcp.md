---
name: "Cloud Run MCP server"
genre: "mcp-server"
url: "https://github.com/GoogleCloudPlatform/cloud-run-mcp"
repo: "GoogleCloudPlatform/cloud-run-mcp"
stars: 649
forks: 128
open_issues: 25
size_kb: 14383
language: "JavaScript"
created: "2025-05-06"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 37
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:54:08.275848+00:00"
---

# Cloud Run MCP server

## 出来ること

- MCP対応のAIエージェントからCloud Runへアプリをデプロイできる。Cloud Runサービスの一覧、詳細、ログとエラーメッセージを取得するツールも提供する。ローカル実行時のみ、ローカルフォルダのデプロイ、GCPプロジェクト一覧、プロジェクト作成も利用できる。

## 目的・背景

- Gemini CLIなどのCLIエージェント、AI対応IDE、アシスタントアプリ、エージェントSDKからCloud Runを操作するためのMCPサーバー。

## 依存関係

- ローカルMCPサーバーとして使う場合、Google Cloud SDKとGoogle Cloud認証が必要。Node.jsまたはDockerで起動できる。READMEはNode.jsのLTS版を推奨している。

## 実行条件

- MCPクライアントにサーバー設定を追加し、Google Cloudアカウントで認証して利用する。`GOOGLE_CLOUD_PROJECT`、`GOOGLE_CLOUD_REGION`、`DEFAULT_SERVICE_NAME`などの環境変数で既定値を設定できる。受信HTTP/SSEリクエストのOAuth 2.0 Bearer token検証は`OAUTH_ENABLED=true`で有効化し、その場合は`GOOGLE_OAUTH_AUDIENCE`が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Google Cloud SDKを導入して`gcloud auth login`と`gcloud auth application-default login`を実行する。MCPクライアント設定に`"cloud-run": {"command":"npx","args":["-y","@google-cloud/cloud-run-mcp"]}`を追加して起動する。Gemini CLI拡張として使う場合は`gemini extensions install https://github.com/GoogleCloudPlatform/cloud-run-mcp`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
