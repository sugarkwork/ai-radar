---
name: "Meshy MCP Server"
genre: "mcp-server"
url: "https://github.com/meshy-dev/meshy-mcp-server"
flags: ["unverified"]
risk_notes: "READMEによると、このローカルパッケージは2027-03-15に動作を終了します。ホスト型サーバーへの切り替え案内があります。元投稿の「1つのプロンプトで生成・リグ・アニメーションまで行う」手順やthree.jsとの連携はREADMEでは確認できません。"
repo: "meshy-dev/meshy-mcp-server"
stars: 119
forks: 30
open_issues: 6
size_kb: 1070
language: "TypeScript"
created: "2026-04-03"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 58
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/chadkowalski70/status/2129956310150271260"]
fetched_at: "2027-01-02T11:41:57.909925+00:00"
---

# Meshy MCP Server

## 出来ること

- Meshyの3D生成プラットフォームをMCPサーバー経由で利用し、3Dモデルやテクスチャの生成、モデルのリギング、アニメーションなどをエージェントから扱うためのサーバーです。READMEには、ローカル版とホスト型の両方が記載されています。

## 目的・背景

- MCPを通じて、AIエージェントがMeshyの3D生成機能を会話から利用できるようにするパッケージです。READMEはローカル版について、2027-03-15以降は動作しないと案内し、ホスト型サーバーとMeshy CLIへの移行先を示しています。

## 依存関係

- ローカル版はNode.js 18以降と、環境変数MESHY_API_KEYに設定するAPIキーが必要です。ホスト型はMeshyアカウントのOAuthまたはAPIキーで接続します。

## 実行条件

- ローカル版はMCPクライアントから起動します。README記載の終了日以降は利用できません。ホスト型の接続先はグローバル向けがhttps://mcp.meshy.ai/mcp、中国向けがhttps://mcp.meshy.cn/mcpです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル版ではNode.js 18以降を用意し、MESHY_API_KEYを設定してMCPクライアントからパッケージを起動します。継続利用する場合は、READMEの案内に従いMCPクライアントへホスト型サーバーURLを登録します。MeshyアカウントでOAuth接続する方法と、APIキーを各リクエストに付ける方法が記載されています。

## 変更履歴

- 2027-01-02: 初回登録
