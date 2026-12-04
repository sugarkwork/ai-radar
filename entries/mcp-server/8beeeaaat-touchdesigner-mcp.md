---
name: "TouchDesigner MCP"
genre: "mcp-server"
url: "https://github.com/8beeeaaat/touchdesigner-mcp"
repo: "8beeeaaat/touchdesigner-mcp"
license: "MIT"
stars: 642
language: "TypeScript"
created: "2025-04-13"
updated: "2026-11-28"
forks: 63
open_issues: 2
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 6010
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120127582322770128"]
fetched_at: "2026-11-28T18:32:04.592356+00:00"
---

# TouchDesigner MCP

## 出来ること

- READMEでは、TouchDesigner WebServer DATとAIモデルをつなぐMCPサーバーと説明されている。ノードの作成・変更・削除、ノードのプロパティやプロジェクト構造の照会、TouchDesigner内でのPythonスクリプトによる制御に対応する。ツールにはノード操作、情報取得、TOPノード出力の画像取得、ノードと子孫のエラー・警告確認などが含まれる。

## 目的・背景

- AIエージェントがTouchDesignerのプロジェクトを操作できるようにすることを目的としている。READMEは、AIモデルとTouchDesigner WebServer DATのブリッジとして説明している。

## 依存関係

- READMEに明記された構成要素は、MCPサーバー、TouchDesigner側のWebServer DAT、および連携用の`mcp_webserver_base.tox`コンポーネント。サーバーパッケージとTouchDesignerコンポーネントは別々のバージョン軸で互換性を確認する。

## 実行条件

- TouchDesignerでWebServer DATと`mcp_webserver_base.tox`コンポーネントを稼働させ、MCPサーバーから接続する。README記載の既定ポートは9981。互換性判定ではコンポーネントのAPIバージョンが使われ、対応範囲より古い、またはメジャー世代が高い場合は実行が停止することがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、利用中のAIエージェントにリポジトリURLを指定してセットアップを依頼する方法を案内し、詳細はInstallation Guideに示している。README本文ではAIエージェントによるインストール実行を行っていない。接続エラー時はTouchDesigner、WebServer DAT、設定ポート（既定9981）、ホスト名を確認する。

## 変更履歴

- 2026-12-04: 初回登録
