---
name: "Arkon"
genre: "rag"
url: "https://github.com/nduckmink/arkon"
repo: "nduckmink/arkon"
license: "unknown"
stars: 1546
language: "Python"
created: "2026-04-30"
updated: "2026-06-03"
forks: 308
open_issues: 32
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9940
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・セキュリティ説明はプロジェクト作者による記述で、独立検証は未確認。ライセンスバッジはPolyForm Internal Use 1.0.0を示すが、ライセンス本文は確認できていないため利用条件の詳細は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124662967178268873"]
fetched_at: "2026-12-27T06:22:07.054250+00:00"
---

# Arkon

## 出来ること

- READMEによると、文書を相互リンク付きの知識Wikiへまとめ、各ページから元文書を追跡できる。Wikiの全文・意味検索、知識グラフ、版履歴、編集提案と承認も説明されている。部門・全社スコープ、ロール別権限、特権操作の監査ログを備え、MCP経由でClaudeなどのAIクライアントからWiki検索・閲覧や編集フローを利用できる。これらはREADMEに記された機能で、独立した動作確認は未実施。

## 目的・背景

- READMEは、社内文書を各自がチャットボットへ貼り付ける運用で生じる文脈の不統一やセキュリティ上の懸念に対し、組織の文書を構造化し、部門や役割に応じてAIクライアントへ提供する知識管理層としてArkonを説明している。

## 依存関係

- README記載の構成はFastAPI、PostgreSQL + pgvector、Redis（arq workers）、MinIO、Next.js、Tailwind CSS、FastMCP。Docker起動にはDockerとDocker Compose、およびAnthropic・Google・OpenAIのいずれかのAIプロバイダーAPIキーが必要とされている。

## 実行条件

- READMEは7つのDockerコンテナで動作すると説明し、推奨構成として1〜20人向けに2 vCPU・4 GB RAM・40 GB SSD、20〜100人向けに4 vCPU・8 GB RAM・100 GB SSD、100人以上向けに8以上のvCPU・16 GB以上のRAM・250 GB以上のNVMe SSDを掲載している。OSはUbuntu 22.04以降またはDebian 12以降。AI推論は外部APIで行うためGPU不要との説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start手順：1) `git clone https://github.com/nduckmink/arkon.git`、2) `cd arkon`、3) `.env.docker.example`を`.env.docker`へコピーし、SECRET_KEY・管理者認証情報・Postgres/MinIOのシークレットを設定、4) `docker compose --env-file .env.docker up -d --build`を実行する。起動後はポータルへアクセスし、Settingsで埋め込み・LLM・VisionモデルとAPIキーを設定する。

## 変更履歴

- 2026-12-27: 初回登録
