---
name: "agentgateway"
genre: "mcp-server"
url: "https://github.com/agentgateway/agentgateway"
repo: "agentgateway/agentgateway"
license: "Apache-2.0"
stars: 7090
language: "Rust"
created: "2025-03-18"
updated: "2026-12-28"
forks: 1266
open_issues: 504
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 75332
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能概要とクイックスタートへのリンクを示すが、具体的な実行条件・依存関係はこの資料内で確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2130765679007600745"]
fetched_at: "2026-12-28T13:33:57.917985+00:00"
---

# agentgateway

## 出来ること

- MCPおよびA2A対応のプロキシとして、エージェントとLLM・ツール・他のエージェント間の通信にセキュリティ、可観測性、ガバナンスを提供するとREADMEは説明する。LLMプロバイダーへのルーティング、MCPツール連携、A2A通信、セルフホストモデル向け推論ルーティング、コンテンツフィルタリング、認証・RBAC・レート制限・TLS・OpenTelemetryに対応すると記載。機能説明はREADME上の記述であり、独立した動作検証はしていない。

## 目的・背景

- 異なるフレームワークや環境をまたぐエージェント通信を管理するためのオープンソースプロキシとして紹介されている。

## 依存関係

- README内では具体的な依存関係を確認できない。

## 実行条件

- スタンドアロン構成ではフラットなYAML設定、Kubernetes構成では組み込みコントローラーとGateway APIを利用する案内がある。必要なOS、バージョン、その他の実行条件はREADME内で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting Startedから、Standalone QuickstartまたはKubernetes Quickstartを参照する。具体的なコマンドや設定手順は添付READMEには記載されていない。

## 変更履歴

- 2026-12-28: 初回登録
