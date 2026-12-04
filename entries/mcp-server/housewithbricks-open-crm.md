---
name: "Open CRM"
genre: "mcp-server"
url: "https://github.com/housewithbricks/open-crm"
repo: "housewithbricks/open-crm"
flags: ["unverified"]
risk_notes: "READMEで機能と手順は確認できるが、実機での動作は未検証。MCP利用先のURLなど一部の接続例は提示資料で省略されている。対応言語はREADMEから確認できない。"
stars: 1
forks: 1
open_issues: 0
size_kb: 1932
language: "TypeScript"
created: "2026-11-06"
updated: "2026-11-10"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/beninthehouse/status/2119580734281125893"]
fetched_at: "2026-11-28T07:11:27.162357+00:00"
---

# Open CRM

## 出来ること

- Web UIとMCPサーバーを同じサービス層で提供するセルフホスト型CRM。READMEによると、オブジェクトやフィールドをデータとして管理し、UIまたはMCPから追加できる。MCPにはread、write、schemaのスコープ別ツールがあり、APIキー単位で権限を設定できる。監査ログから記録やスキーマの変更を取り消す機能、破壊的なスキーマ変更を承認待ちにする仕組み、保存ビュー、CSVのインポートとエクスポート、署名付きWebhookも説明されている。

## 目的・背景

- READMEでは、人とAIエージェントが同じCRMを利用し、エージェントがオブジェクトやフィールドを拡張できる小規模なセルフホスト型CRMとして紹介されている。

## 依存関係

- README記載の構成は、Postgres、Node.jsサーバー、TanStack Start（React 19）、Hono、postgres.js。ローカル開発にはNode 22、pnpm、Postgresが必要。

## 実行条件

- Dockerが動く環境で、コンテナ1つとPostgresを使ってセルフホストする構成が案内されている。ローカル開発ではPostgresを用意し、READMEの例に従ってDATABASE_URLとADMIN_PASSWORDを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の起動例は、`git clone https://github.com/housewithbricks/open-crm.git && cd open-crm`、`.env.example`を`.env`へコピーして`ADMIN_PASSWORD`を設定し、`docker compose up -d`を実行する手順。自動HTTPSを使う場合は`.env`に`DOMAIN`を設定して`docker compose --profile https up -d`を実行する。エージェント接続にはSettings → API keys & MCPでキーを作成する。

## 変更履歴

- 2026-12-04: 初回登録
