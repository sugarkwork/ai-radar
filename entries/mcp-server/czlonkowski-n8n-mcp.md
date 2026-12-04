---
name: "n8n-MCP"
genre: "mcp-server"
url: "https://github.com/czlonkowski/n8n-mcp"
repo: "czlonkowski/n8n-mcp"
license: "MIT"
stars: 23342
language: "TypeScript"
created: "2025-06-07"
updated: "2026-12-03"
forks: 3679
open_issues: 60
commits_30d: 41
commit_cadence: "daily"
commits_90d: 100
size_kb: 1184560
archived: false
flags: ["unverified"]
risk_notes: "なし"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Y0urDumble/status/2120587202404962567"]
fetched_at: "2026-12-03T23:16:32.054273+00:00"
---

# n8n-MCP

## 出来ること

- n8nのPublic APIを使い、AIアシスタントから実行エラーの確認、既存ワークフローの部分編集、検証・自動修正、トリガー経由のテスト、認証情報やデータテーブル等の管理、新規ワークフロー作成を行う。組み込みのn8n MCPサーバーと併用すると、固定データでのテスト実行などPublic APIでできない操作も扱える。ドキュメント・検証用に3,870ノードと2,352テンプレートを収録するとREADMEは説明している。

## 目的・背景

- n8nワークフローの構築・運用をAIアシスタントから支援する、n8n本体とは別のオープンソースMCPサーバー。単一の新しいn8n環境でワークフロー編集が中心なら組み込みMCPで足りる場合があり、複数インスタンス、認証情報の作成・更新・削除、古いn8n環境での機能利用、自動修正や監査などが必要な場合に追加する選択肢として説明されている。

## 依存関係

- 接続先でワークフロー・実行機能を使うには、Public APIを有効にしたn8nインスタンスが必要。Public APIで扱えない操作を組み込みMCPサーバー経由で行う場合は、N8N_MCP_ACCESS_TOKENを設定する。

## 実行条件

- READMEはホスト型サービスのほか、npx、Docker、Railway、ローカルインストールでの利用を案内している。組み込みMCPとの機能連携や認証情報操作など、一部機能は接続方法またはn8nのバージョン/API機能に依存する。重要な本番ワークフローは複製またはステージング環境で試すよう作者が注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 最短の試用方法としてREADME記載のdashboard.n8n-mcp.comを利用し、n8nインスタンスとMCPクライアントを接続する。セルフホストする場合はREADMEのSelf-Hosting Guideからnpx、Docker、Railway、ローカル導入の手順を選ぶ。

## 変更履歴

- 2026-12-04: 初回登録
