---
name: "OpenAgentCore"
genre: "agent-framework"
url: "https://github.com/MiniMax-AI/OpenAgentCore"
flags: ["unverified"]
risk_notes: "投稿にあるv0.23.0のサブエージェント最大25件、別スレッドでの実行、MCPサーバー対応、Vault連携ヘッダーは、添付READMEでは確認できません。"
repo: "MiniMax-AI/OpenAgentCore"
stars: 392
forks: 52
open_issues: 28
size_kb: 46528
language: "Go"
created: "2026-09-21"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 82
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/VoltableCom/status/2134579152581779802"]
fetched_at: "2026-12-21T03:44:13.043376+00:00"
---

# OpenAgentCore

## 出来ること

- READMEは、ツールを使い長時間動作するエージェントを、各自のサンドボックス内で実行するオープンソース実装と説明しています。モデルは利用者側で接続します。投稿にあるサブエージェントやMCPの詳細は、このREADMEでは確認できません。

## 目的・背景

- READMEは「Managed Agents」のオープンソース実装と位置付け、エージェント定義を一度作成して、長時間のセッションでツールを使わせる構成を案内しています。

## 依存関係

- QuickstartはDockerを使用します。READMEのCLI例ではサーバーのAPIキーとモデル指定も使います。

## 実行条件

- READMEのQuickstart対象はDockerをインストールしたLinuxです。CLIの例はサーバーのAPI URLとAPIキーを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxでDockerを用意し、README記載のインストールスクリプトを実行します。表示されたConsoleのURLを開いてアカウントを作成し、モデル接続、エージェント作成、最初のメッセージ送信を行います。

## 変更履歴

- 2026-12-21: 初回登録
