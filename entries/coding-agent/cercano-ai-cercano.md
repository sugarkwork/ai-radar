---
name: "Cercano"
genre: "coding-agent"
url: "https://github.com/cercano-ai/Cercano"
repo: "cercano-ai/Cercano"
license: "Apache-2.0"
stars: 14
language: "Go"
created: "2025-11-23"
updated: "2026-12-26"
forks: 3
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 69864
archived: false
flags: ["unverified"]
risk_notes: "投稿が案内する「3段階のパーミッションモード」の詳細は、提供されたREADMEでは確認できない。READMEは権限機能の詳細ではなく、開発・構成概要を中心に説明している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132735920440807925"]
fetched_at: "2026-12-26T11:03:55.629703+00:00"
---

# Cercano

## 出来ること

- READMEでは、ターミナルUIを備え、組み込みの委任機能とクラウド／ローカル推論を設定できるAIコーディングエージェントとして紹介されている。共有エージェントが実行、モデルルーティング、権限、会話保存を担い、CLIは別のGoモジュールとして動作する。

## 目的・背景

- READMEは開発・計画向けの概要で、利用者向けの導入・初回設定・利用手順は製品サイトのドキュメントへ案内している。

## 依存関係

- READMEによると、エージェントとCLIはGoで構成され、CLIはgRPCクライアントとして動作する。詳細なビルド手順は開発者ガイドを参照するよう案内されている。

## 実行条件

- README記載の配布条件では、macOSはApple SiliconとmacOS 12以降が必要。Windows x64は実験的で未署名、Linux amd64／arm64も実験的とされる。arm64パッケージは実機で未テストと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは初回起動時に `cercano-cli` を実行してセットアップ画面に従う手順を案内している。CLIがローカルエージェントを自動起動すると記載されている。

## 変更履歴

- 2026-12-26: 初回登録
