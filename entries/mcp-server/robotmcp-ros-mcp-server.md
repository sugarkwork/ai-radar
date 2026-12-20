---
name: "ROS MCP Server"
genre: "mcp-server"
url: "https://github.com/robotmcp/ros-mcp-server"
repo: "robotmcp/ros-mcp-server"
license: "Apache-2.0"
stars: 1594
language: "Python"
created: "2025-04-11"
updated: "2026-12-20"
forks: 230
open_issues: 25
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 167583
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・利用例はプロジェクト側の説明であり、独立した実機検証ではありません。個別環境での動作、再現性、詳細な導入手順は未確認です。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/hsianghui/status/2134669838383755514"]
fetched_at: "2026-12-20T19:32:04.110296+00:00"
---

# ROS MCP Server

## 出来ること

- 公式READMEによると、MCPクライアントからROSロボットのトピックをpublish・subscribeし、サービスやアクションを呼び出し、パラメータ設定、センサーデータ取得、状態監視を行う構成です。READMEは、利用可能なトピック・サービス・アクションと型をLLMが発見できること、既存のロボットソースコードを変更せずに使えることも説明しています。これらはプロジェクト側の機能説明で、個別環境での動作は未検証です。

## 目的・背景

- ROS環境とLLMをMCP経由で接続し、既存ロボットの観測や制御に利用するためのサーバーです。READMEはClaude、GPT、GeminiなどのLLMと、Claude Code、Codex CLI、Gemini CLI、Claude Desktop、ChatGPT、CursorなどのMCPクライアントを例示しています。

## 依存関係

- READMEに明記された実行要件はPython 3.10以上、pip 23.0以上です。ROS側では既存環境にrosbridgeノードを追加する構成が説明されています。追加の依存パッケージや個別環境の要件は、提示されたREADME本文だけでは確認できません。

## 実行条件

- READMEはROS 2（Jazzy、Humbleなど）およびROS 1ディストリビューションとの互換性を説明しています。MCP互換クライアントが必要です。対象ROS環境やクライアントごとの設定条件は、提示されたREADME本文だけでは特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された概要手順は、既存のROS環境へrosbridgeノードを追加し、ROS MCP ServerをMCP互換クライアントに接続することです。READMEは詳細なインストールガイド（docs/install/installation.md）を案内していますが、その本文は今回の資料に含まれないため、具体的なコマンドや設定値は確認できません。

## 変更履歴

- 2026-12-20: 初回登録
