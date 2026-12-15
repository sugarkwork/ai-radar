---
name: "Magic UI MCP server"
genre: "mcp-server"
url: "https://github.com/magicuidesign/mcp"
repo: "magicuidesign/mcp"
license: "MIT"
stars: 236
language: "TypeScript"
created: "2025-04-16"
updated: "2026-11-27"
forks: 40
open_issues: 5
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 15
size_kb: 362
archived: false
flags: ["unverified"]
risk_notes: "動作は独立検証していない。READMEによると、MCPクライアントには呼び出せるツール数の制限がある場合があり、広義のカテゴリ（widgets、media、devicesなど）はAPI上で第一級カテゴリとして扱われない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/awe0_io/status/2121634877909172604"]
fetched_at: "2026-12-15T21:21:44.397638+00:00"
---

# Magic UI MCP server

## 出来ること

- Magic UIのMCPサーバー。READMEによると、レジストリ項目の一覧（名前・説明）を取得し、個別項目の詳細としてインストール手順や任意でソース、関連項目、使用例を取得できる。READMEの使用例はロゴのマーキー、ぼかして消えるテキストアニメーション、グリッド背景。

## 目的・背景

- READMEは、Magic UIのレジストリをライブで参照する小さな汎用ツール群として説明している。クライアントによってMCPツール呼び出し数に制限があることを考慮し、広い意味のカテゴリを固定のカテゴリ群として提供しない。

## 依存関係

- README記載の起動設定は `npx -y @magicuidesign/mcp@latest` を使う。

## 実行条件

- README記載の対応クライアントは Cursor、Windsurf、Claude、Cline、Roo Cline。Node.jsのバージョンなど、追加の実行条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動設定例では、IDEのMCP設定に `mcpServers` の項目 `magicuidesign-mcp` を追加し、`command` を `npx`、`args` を `["-y", "@magicuidesign/mcp@latest"]` にする。別の方法として `npx @magicuidesign/cli@latest install <client>` を案内している。

## 変更履歴

- 2026-12-15: 初回登録
