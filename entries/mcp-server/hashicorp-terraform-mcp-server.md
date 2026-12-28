---
name: "Terraform MCP Server"
genre: "mcp-server"
url: "https://github.com/hashicorp/terraform-mcp-server"
repo: "hashicorp/terraform-mcp-server"
license: "MPL-2.0"
stars: 1578
language: "Go"
created: "2025-04-19"
updated: "2026-12-21"
forks: 208
open_issues: 38
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 78
size_kb: 13098
archived: false
flags: ["unverified"]
risk_notes: "READMEは接続先のTerraformデータがMCPクライアントやLLMに公開される場合があると注意している。信頼できないクライアントやLLMでは使用しないこと。実用性と再現性は独立検証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Astrodevil_/status/2125552647034094077"]
fetched_at: "2026-12-28T22:16:05.485486+00:00"
---

# Terraform MCP Server

## 出来ること

- Terraform Registryの公開API、HCP TerraformおよびTerraform Enterpriseと連携するMCPサーバー。READMEには、プロバイダー・モジュール・ポリシーの参照、ワークスペースの管理、変数・タグ・runの操作、Streamable HTTPモードでのOpenTelemetryメトリクス対応が記載されている。機能説明は公式READMEの記述であり、独立した動作確認はしていない。

## 目的・背景

- Infrastructure as Code開発で、Terraform RegistryおよびHCP Terraform APIとの自動化・対話を可能にすることを目的とする。

## 依存関係

- コンテナ環境で使う場合はDockerが必要。MCP対応のAIアシスタントが必要。

## 実行条件

- READMEにはstdioとStreamable HTTPの両トランスポートが記載されており、既定はstdio。HTTP利用時の環境変数にはTRANSPORT_MODE=streamable-http、TRANSPORT_HOST、TRANSPORT_PORT、MCP_ENDPOINTがある。Terraform Enterprise/HCP TerraformへのAPI接続先はTFE_ADDRESSで指定でき、APIトークン用のTFE_TOKENも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPrerequisitesに従い、必要に応じてDockerを用意し、MCP対応AIアシスタントを導入する。接続先に応じてTFE_ADDRESSやTFE_TOKENを設定する。READMEには各クライアント別の設定手順も案内されている。

## 変更履歴

- 2026-12-28: 初回登録
