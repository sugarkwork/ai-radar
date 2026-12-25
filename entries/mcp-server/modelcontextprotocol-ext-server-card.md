---
name: "MCP Server Cards"
genre: "mcp-server"
url: "https://github.com/modelcontextprotocol/ext-server-card"
flags: ["unverified"]
risk_notes: "実験段階であり、正式なMCP拡張としては未承認。自動発見・接続の実環境での動作は未確認。"
repo: "modelcontextprotocol/ext-server-card"
stars: 33
forks: 10
open_issues: 22
size_kb: 376
language: "TypeScript"
created: "2026-04-27"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2133584252071518698"]
fetched_at: "2026-12-25T02:13:14.195388+00:00"
---

# MCP Server Cards

## 出来ること

- リモートMCPサーバーの名前、バージョン、接続先URL、ヘッダー、対応プロトコルバージョンなどをJSONで記述する。READMEによると、AI Catalog経由でカードを発見できる設計。Tools・Resources・Promptsの一覧はカードに含めず、実行時に標準の一覧取得操作を使う。

## 目的・背景

- クライアントがリモートサーバーの接続情報を発見できるようにする提案。SEP-2127を追跡する実験的な拡張で、ローカルインストール情報はMCP Registry側の対象。

## 依存関係

- TypeScriptのschema.tsを原本とし、JSON Schema 2020-12を生成する。READMEではnpm、ajv、tsc、Prettierを使用する手順を示している。

## 実行条件

- スキーマ利用者は同梱のschema.jsonを直接取得できる。開発時はnpm installを使用する。Node.jsやnpmのバージョン要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキーマを利用する場合はschema.jsonを参照する。開発する場合はnpm install、npm run generate、npm run validate、npm run checkの順に実行する。schema.tsを変更した際は生成したschema.jsonも同じコミットに含める。

## 変更履歴

- 2026-12-25: 初回登録
