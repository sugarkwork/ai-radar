---
name: "MCP PHP SDK"
genre: "mcp-server"
url: "https://github.com/modelcontextprotocol/php-sdk"
repo: "modelcontextprotocol/php-sdk"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEには必要なPHPバージョンの記載がなく、ライセンスは新規貢献分がApache-2.0、既存コードがMITとされている。 GitHub APIでライセンスを確認できていません。"
stars: 1693
forks: 215
open_issues: 68
size_kb: 3606
language: "PHP"
created: "2025-07-15"
updated: "2026-11-27"
archived: false
commits_30d: 85
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/xiaoanlab/status/2119951303644488141"]
fetched_at: "2026-12-03T07:16:19.128766+00:00"
---

# MCP PHP SDK

## 出来ること

- MCPサーバーとクライアントをPHPで実装するための、フレームワーク非依存SDK。サーバー機能としてツール、リソース、プロンプト、STDIO・HTTPトランスポート、セッション、認可などを提供するとREADMEに記載されている。クライアントからサーバーへ接続し、ツール一覧取得やツール呼び出しを行う例も掲載されている。

## 目的・背景

- Model Context Protocol（MCP）のPHP向け公式SDK。PHP FoundationとSymfonyプロジェクトの協力で開発され、READMEでは初回メジャーリリースまで実験的と説明されている。

## 依存関係

- 基本のインストールは `composer require mcp/sdk`。サーバーの例で使われる `setDiscovery()` には `symfony/finder` が必要で、必要な場合は `composer require symfony/finder` と案内されている。

## 実行条件

- PHP向けSDK。READMEには必要なPHPのバージョンや実行環境の詳細は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Composerで `mcp/sdk` をインストールする。サーバーはPHPクラスに `#[McpTool]` や `#[McpResource]` を付け、`Server::builder()` で構成して `StdioTransport` などで実行する。クライアントは `Client::builder()` で作成し、トランスポートで接続して `listTools()` や `callTool()` を呼び出す。詳しい手順はREADMEが案内する First server、Transports、Connecting to a server を参照。

## 変更履歴

- 2026-12-04: 初回登録
