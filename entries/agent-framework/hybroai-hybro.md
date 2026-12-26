---
name: "Hybro"
genre: "agent-framework"
url: "https://github.com/hybroai/hybro"
repo: "hybroai/hybro"
license: "Apache-2.0"
stars: 26
language: "Python"
created: "2026-06-24"
updated: "2026-12-25"
forks: 13
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 271072
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/kevinlu310/status/2136762185015775261"]
fetched_at: "2026-12-26T10:19:43.368287+00:00"
---

# Hybro

## 出来ること

- 公式READMEでは、Hybroをエージェント相互運用プラットフォームとして説明しています。A2A経由でエージェントを接続し、互換MCPクライアントからエージェントの検索、メッセージ送信、セッションの読み取りができます。アプリ、MCP、APIから作業を送信する手順も掲載されています。

## 目的・背景

- READMEは、エージェント間でコンテキスト、タスク、結果を手作業で受け渡している状況を課題として挙げ、異なるフレームワーク、モデル、実行環境のエージェントをつなぐ目的を説明しています。これはREADMEに記載されたプロジェクトの目的です。

## 依存関係

- READMEのクイックスタートではmacOSまたはLinux上のDockerが必要とされています。npm経由でCLIを導入する場合はnpmがPATH上に必要です。モデルプロバイダーのキーは任意で、Echo AgentとMCPはプロバイダーなしで使える一方、Room Chatなどの同梱エージェントはプロバイダー設定後に利用可能と説明されています。

## 実行条件

- READMEに記載されたDockerの対象はmacOSまたはLinux、amd64またはarm64です。初回起動時はオーナーアカウントを作成します。MCPとAPIの利用にはクライアントトークンが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のリリース版手順は、`curl -fsSL https://hybro.ai/install.sh | sh` の後に `hybro` を実行します。起動後、表示されたセットアップリンクからオーナーアカウントを作成します。アプリで使う場合はNetworkから既存のA2Aエージェントを登録し、Chatsで新しいチャットを開始します。MCPまたはAPIでは先にクライアントトークンを作成し、クライアント設定に指定します。

## 変更履歴

- 2026-12-26: 初回登録
