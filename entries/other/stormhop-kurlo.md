---
name: "Kurlo"
genre: "other"
url: "https://github.com/stormhop/kurlo"
flags: ["unverified"]
risk_notes: "起動時間・メモリ・ダウンロードサイズはREADME記載の作者側測定値で、独立した実測ではありません。"
repo: "stormhop/kurlo"
stars: 243
forks: 15
open_issues: 2
size_kb: 330715
language: "TypeScript"
created: "2026-05-25"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136992013660934574"]
fetched_at: "2026-12-27T04:19:41.437175+00:00"
---

# Kurlo

## 出来ること

- HTTP、GraphQL、gRPC、WebSocket、Socket.IO、SSE、Kafka、NATS、RabbitMQ、MQTT、SOAP、MCP、AIリクエストに対応するとREADMEに記載されています。リクエストはYAMLファイルとしてGitワークスペースに保存できます。Postman、Insomnia、Bruno、OpenAPI、HAR、cURLからのインポート、Postmanのpm.*スクリプト互換、CLIでのリクエスト実行とテスト、MCPサーバーも案内されています。Agent modeは任意機能で、利用者自身のモデル、Claude CodeまたはCodexを使い、変更には承認が必要と説明されています。

## 目的・背景

- READMEは、アカウント登録なしでチームがGitホスト経由でワークスペースを共有でき、全機能を無料で利用できると説明しています。リクエストをYAMLで保存し、API変更と同じプルリクエストでレビューする使い方を案内しています。

## 依存関係

- READMEはGoとシステムWebViewで構築し、Electronを使わないと説明しています。追加の依存関係はREADMEに記載されていません。

## 実行条件

- README記載の配布対象は、macOS 15以降（Apple Silicon、Intel）、Windows 10/11（x64、arm64）、Linux（x64）です。CLIはデスクトップアプリなしでも利用できると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIからワークスペースのリクエストとテストを実行する例として、`npx -y @kurlo/cli run ./workspace --env CI` がREADMEに掲載されています。Claude Code、Codex、Cursor向けのMCP設定例は `npx -y @kurlo/cli mcp install --env Staging` です。

## 変更履歴

- 2026-12-27: 初回登録
