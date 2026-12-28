---
name: "obsidian-mcp-server"
genre: "mcp-server"
url: "https://github.com/cyanheads/obsidian-mcp-server"
repo: "cyanheads/obsidian-mcp-server"
license: "Apache-2.0"
stars: 735
language: "TypeScript"
created: "2025-01-23"
updated: "2026-12-27"
forks: 111
open_issues: 13
commits_30d: 37
commit_cadence: "daily"
commits_90d: 84
size_kb: 4864
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ugurunsoz/status/2130814756080488941"]
fetched_at: "2026-12-28T08:34:23.058678+00:00"
---

# obsidian-mcp-server

## 出来ること

- 公式READMEによると、Obsidian Local REST API plugin経由でvaultのノートを読み取り、検索、作成、移動し、見出し・ブロック・frontmatterの一部を編集できます。タグ管理や、STDIO／Streamable HTTPでのMCP接続にも対応すると説明されています。READMEには15 toolsと3 resourcesが記載されています。

## 目的・背景

- Obsidian vault内のノート、タグ、frontmatterをMCP経由で扱うサーバーです。フォルダー単位の読み書き権限も組み込まれているとREADMEに記載されています。

## 依存関係

- READMEではObsidian Local REST API pluginを利用すると説明されています。MCP SDK、Bunのバージョン表示もありますが、提示されたREADME抜粋だけでは必要な依存関係の全容は確認できません。

## 実行条件

- READMEのバッジにはBun v1.4.4+、MCP SDK ^2.6.0、TypeScript ^7.1.2とあります。STDIOまたはStreamable HTTPで接続できます。OS別条件や導入手順の詳細は提示されたREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはClaude Desktop向けインストール導線と、GitHub Copilot向けのMCP設定例を掲載しています。実際のvault接続にはObsidian Local REST API pluginを使うと説明されています。提示された抜粋ではAPIキーの取得・設定を含む一連の手順までは確認できません。

## 変更履歴

- 2026-12-28: 初回登録
