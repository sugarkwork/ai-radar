---
name: "Airbyte"
genre: "rag"
url: "https://github.com/airbytehq/airbyte"
repo: "airbytehq/airbyte"
license: "unknown"
stars: 22566
language: "Python"
created: "2020-07-27"
updated: "2026-12-24"
forks: 5518
open_issues: 2871
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 726421
archived: false
flags: ["unverified"]
risk_notes: "README上の説明に基づく。実機での動作や、投稿が述べるデータ品質とAIシステムの信頼性との効果は独立検証していない。ライセンスはREADMEでLICENSEファイルとライセンスFAQへ案内されているが、提供されたREADME本文だけでは詳細な適用条件を確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136615978356117956"]
fetched_at: "2026-12-26T15:18:23.007350+00:00"
---

# Airbyte

## 出来ること

- API、データベース、データウェアハウス、データレイク、ファイル等のソースからデータを移動・同期するELTパイプライン基盤。READMEは700以上のコネクタを案内している。AIエージェントはAirbyte MCPを通じてデータパイプラインの作成・管理、同期のトラブルシューティング、ログの参照などを行える。Cloud限定のコンテキストレイヤーでは、対応ソースのライブデータ読み取りや対応先の検索が可能と説明されている。

## 目的・背景

- データソースと宛先をつなぐデータ移動を提供し、データウェアハウス、データレイク、AIエージェント等へデータを届けることを目指すとREADMEに記載。投稿者は、AIエージェントの信頼性にはデータ基盤が重要だとしてAirbyteをデータ統合プロジェクトの一つに挙げている。この効果の評価は投稿者の説明であり、独立検証ではない。

## 依存関係

- README本文には、Airbyte Coreの具体的な依存パッケージ一覧は記載されていない。Cloud向けMCP接続はOAuthサインインを案内し、Coreのセルフマネージド構成はローカルでデプロイ済み環境のAPIに接続すると説明されている。

## 実行条件

- READMEはAirbyte CoreのデプロイまたはAirbyte Cloudの利用を案内している。Airbyte CloudのMCPはホストサーバー `https://mcp.airbyte.com/mcp` にOAuthで接続し、Core向けのセルフマネージドMCPはデプロイ済み環境のAPIに対してローカルで動作すると記載。具体的なOS・ハードウェア要件は提供されたREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Airbyte CoreをデプロイするかAirbyte Cloudを利用する。2. 利用するソースと宛先に合わせてコネクタを選び、クイックスタートの手順でデータ移動・同期を設定する。AIエージェントから操作する場合は、READMEが案内するMCP概要とCloudまたはセルフマネージド向けセットアップガイドに従う。

## 変更履歴

- 2026-12-26: 初回登録
