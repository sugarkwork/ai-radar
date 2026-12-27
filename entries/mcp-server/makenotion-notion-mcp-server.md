---
name: "Notion MCP Server（セルフホスト版）"
genre: "mcp-server"
url: "https://github.com/makenotion/notion-mcp-server"
repo: "makenotion/notion-mcp-server"
license: "MIT"
stars: 4761
language: "TypeScript"
created: "2025-03-10"
updated: "2026-12-18"
forks: 663
open_issues: 221
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1535
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEに「no longer actively maintained or supported」とあり、IssueやPRも積極的に監視されないと説明されています。 このローカル実装は積極的に保守・サポートされていません。公式READMEはホスト型のRemote Notion MCPを推奨しています。記載された手順の実用性・再現性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131276901343740025"]
fetched_at: "2026-12-27T20:34:49.480798+00:00"
---

# Notion MCP Server（セルフホスト版）

## 出来ること

- Notion API向けのMCPサーバー。READMEでは、Notionページやデータソースの検索・取得・更新などのAPI由来ツールを提供すると説明されています。ページ本文はMarkdown形式で読み取り・編集でき、v2.0.0ではデータソース関連ツールが追加されています。

## 目的・背景

- Notion APIをAIエージェントから利用するためのセルフホスト実装です。公式READMEは、機能や保守状況の面でRemote Notion MCPを推奨し、このリポジトリは積極的に保守・サポートされていないと説明しています。

## 依存関係

- npm経由の設定例ではnpxと@notionhq/notion-mcp-serverを使用し、Notion integration tokenをNOTION_TOKENとして渡します。高度な設定例ではOPENAPI_MCP_HEADERSにAuthorizationとNotion-Versionを指定します。

## 実行条件

- READMEにはCursor、Claude、Zed、GitHub Copilot CLI向けのMCP設定例があります。利用するNotionページやデータベースをintegrationに接続する手順も記載されています。Dockerイメージは公開しておらず、READMEはリポジトリからローカルビルドするよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Notionでinternal integrationを作成し、利用するページへのアクセスを許可します。クライアントのMCP設定に、READMEの例に従ってnpxで@notionhq/notion-mcp-serverを起動する設定とNOTION_TOKENを追加します。

## 変更履歴

- 2026-12-27: 初回登録
