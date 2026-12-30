---
name: "mcp-use"
genre: "mcp-server"
url: "https://github.com/mcp-use/mcp-use"
repo: "mcp-use/mcp-use"
license: "MIT"
stars: 11119
language: "TypeScript"
created: "2025-03-28"
updated: "2026-12-29"
forks: 1598
open_issues: 154
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 149580
archived: false
flags: ["unverified"]
risk_notes: "投稿にある毎秒10,982操作、公式MCP TypeScript SDK v2比36%増、インストールサイズ82%減、OAuth対応の記述は、添付されたREADMEでは確認できない。投稿本文ではスループット値をechoツールによるプロジェクト側の測定と説明しており、独立検証値ではない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/TiagerBao/status/2138054026730393648"]
fetched_at: "2026-12-30T18:01:35.006438+00:00"
---

# mcp-use

## 出来ること

- MCPサーバーの作成、テスト、デプロイを支援するTypeScriptフレームワーク。READMEでは、ツールにReact Viewを結び付ける例、ブラウザーまたはCLIからのInspector利用、ローカルサーバーをChatGPTやClaudeで試すためのトンネルを紹介している。

## 目的・背景

- サーバー、TypeScript設定、開発用スクリプト、Inspector、React View用パイプラインを含む雛形を作り、MCPアプリの開発から確認までを支援する構成として説明されている。

## 依存関係

- READMEの例ではmcp-useとzodをインポートしている。READMEに記載された範囲では、依存パッケージの全一覧や必要バージョンは確認できない。

## 実行条件

- READMEの開始手順は `npx -y create-mcp-use-app@latest` で雛形を作り、生成したプロジェクトで `npm run dev` を実行するもの。必要なNode.jsやnpmのバージョンはREADMEの提示範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx -y create-mcp-use-app@latest` を実行してプロジェクトを生成する。
2. 生成したプロジェクトで `npm run dev` を実行する。
3. READMEのQuickstart例を参考に、`MCPServer`、Zodスキーマ、`server.tool`を使ってツールを定義する。
4. React Viewを使う場合は、ツールの`view.name`に対応するディレクトリへViewを作成する。

## 変更履歴

- 2026-12-30: 初回登録
