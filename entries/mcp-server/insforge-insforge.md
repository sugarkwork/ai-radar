---
name: "InsForge"
genre: "mcp-server"
url: "https://github.com/InsForge/InsForge"
repo: "InsForge/InsForge"
stars: 13400
forks: 1258
open_issues: 287
size_kb: 155208
language: "TypeScript"
created: "2025-07-29"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 7
commits_90d: 71
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2122914948820951254"]
fetched_at: "2026-12-23T13:00:09.951234+00:00"
---

# InsForge

## 出来ること

- READMEによると、MCP対応のコーディングエージェントから認証、PostgreSQL、S3互換ストレージ、エッジ関数、モデルゲートウェイなどを操作できる。スキーマやログの取得、マイグレーション、バケット作成などに対応すると説明されている。MCPはセルフホストとクラウド、CLI＋Skillsはクラウド限定。

## 目的・背景

- コーディングエージェントがバックエンドの状態を参照し、設定やデプロイを進めるためのプラットフォーム。READMEはComputeを限定プレビューと記載している。

## 依存関係

- セルフホストにはDockerとCompose v2が必要。MCP接続にはMCP対応エージェントを使用する。

## 実行条件

- セルフホストの設定ではAPI_BASE_URLとVITE_API_BASE_URLをブラウザーから利用するURLに合わせる。複数プロジェクトではCOMPOSE_PROJECT_NAMEとポートを分ける必要がある。ソースから構築する場合はJWT_SECRET、ENCRYPTION_KEY、POSTGRES_PASSWORD、ROOT_ADMIN_PASSWORDを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. クラウド版は https://insforge.dev を参照する。セルフホストではREADME指定のdeploy/setup.shで ~/insforge をセットアップする。
2. .envのAPI_BASE_URLとVITE_API_BASE_URLを編集し、同ディレクトリで `docker compose up -d` を実行する。
3. READMEのConnect InsForge MCPに従ってエージェントにMCPサーバーを接続する。添付資料では接続先リンクの一部が省略されている。
4. エージェントに `I'm using InsForge as my backend platform, call InsForge MCP's fetch-docs tool to learn about InsForge instructions.` と送って接続を確認する。

## 変更履歴

- 2026-12-23: 初回登録
