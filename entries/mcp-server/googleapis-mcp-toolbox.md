---
name: "MCP Toolbox for Databases"
genre: "mcp-server"
url: "https://github.com/googleapis/mcp-toolbox"
repo: "googleapis/mcp-toolbox"
license: "Apache-2.0"
stars: 17038
forks: 1824
open_issues: 427
size_kb: 1469506
language: "Go"
created: "2024-06-07"
updated: "2026-12-03"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:48:27.406634+00:00"
---

# MCP Toolbox for Databases

## 出来ること

- READMEによると、データベースへ接続するMCPサーバーとして、事前構築の汎用ツールによるスキーマ探索やSQL実行、独自ツールの定義に対応する。Restricted Access、Structured Queries、Semantic Searchを使ったツール構築、接続プーリング、統合認証、OpenTelemetry対応もREADMEで説明されている。これらの効果や運用時の安全性は独立に検証していない。

## 目的・背景

- READMEでは、AIエージェント、IDE、アプリケーションから企業データベースを利用するためのオープンソースMCPサーバーと説明されている。すぐ使える汎用ツールと、本番向けのカスタムツール構築フレームワークという二つの用途を掲げる。

## 依存関係

- READMEの設定例ではMCPクライアント設定に `npx` と `@toolbox-sdk/server` を指定する。カスタム構成では `tools.yaml` にデータソース、ツール、ツールセットなどを定義する。データベースへの接続には、対象データベースに応じた設定と環境変数が必要とされる。

## 実行条件

- READMEの事前構築ツール例では、MCP対応クライアントにサーバー設定を追加し、対象データベースに応じた環境変数を設定する。`--prebuilt=<database>` で標準ツールを利用し、`--prebuilt=<database>/<toolset>` でツールセットを指定できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例をMCPクライアント設定へ追加する。PostgreSQLの例は `command` が `npx`、`args` が `-y`, `@toolbox-sdk/server`, `--prebuilt=postgres`, `--stdio`。続けて対象データベース用の環境変数を設定する。カスタムツールの場合は `tools.yaml` に source と tool を定義し、必要に応じて `--config tools.yaml` を指定する。

## 変更履歴

- 2026-12-04: 初回登録
