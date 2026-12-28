---
name: "AstraCollab agent stack（NAH）"
genre: "coding-agent"
url: "https://github.com/AstraCollab/astracollab"
repo: "AstraCollab/astracollab"
license: "unknown"
stars: 1
language: "TypeScript"
created: "2025-09-01"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 7700
archived: false
flags: ["unverified"]
risk_notes: "投稿記載のv0.0.1-beta.15およびMITライセンスは、提供されたREADMEでは確認できない。READMEに記載されたnpm公開版はnah-ai 0.0.1-beta.9。投稿のOpenRouter無料モデル、APIキーのシステムキーチェーン保存、web_fetchのMarkdown変換、SQLite記憶、Studioの機能詳細も、このREADMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137469680784900370"]
fetched_at: "2026-12-28T15:35:14.841339+00:00"
---

# AstraCollab agent stack（NAH）

## 出来ること

- READMEでは、`nah-ai`をターミナルコーディングエージェントとして紹介し、権限モード、実行中の指示変更、実行ごとのセッションを挙げている。`not-another-harness`はエージェントSDKで、ストリーミングイベント、ツール実行、ステップ・トークン予算、実行中のコンテキスト圧縮などを備えると説明されている。これらはREADME上の機能説明で、独立した動作検証はしていない。

## 目的・背景

- READMEは、SDK・CLI・Studioを分けた構成として説明している。SDKは製品への組み込み、CLIはリポジトリ内での作業、Studioはエージェントの実行状況の確認を用途としている。

## 依存関係

- README記載のCLI実行条件はNode.js 22.19以上。リポジトリのパッケージ管理にはpnpm 10.13.1を指定している。SDKはNode.js 20.6以上と記載されている。

## 実行条件

- READMEのCLI導入例は `npm install -g nah-ai` の後、作業対象のプロジェクトで `nah` を実行する手順。README掲載時点でのnah-aiのnpm公開版は0.0.1-beta.9。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Node.js 22.19以上の環境で `npm install -g nah-ai` を実行し、対象プロジェクトへ移動して `nah` を起動する。

## 変更履歴

- 2026-12-28: 初回登録
