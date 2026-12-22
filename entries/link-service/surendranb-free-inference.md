---
name: "Free Inference"
genre: "link-service"
url: "https://github.com/surendranb/free-inference"
repo: "surendranb/free-inference"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は394モデルとしていますが、公式READMEは2026-12-21時点で391モデルと記載しています。 投稿は394モデルと述べていますが、提供された公式READMEの2026-12-21時点の記載は391モデルです。README記載のモデル数・無料枠・利用条件は変動し得るうえ、個々の提供者の条件や利用可否はこの確認では独立検証していません。"
stars: 13
forks: 5
open_issues: 0
size_kb: 1146
language: "Python"
created: "2026-08-12"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 45
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Wangdaso/status/2135155861433496018"]
fetched_at: "2026-12-22T00:04:35.751988+00:00"
---

# Free Inference

## 出来ること

- 無料枠のあるAI・LLM推論サービスを一覧し、テキスト、音声認識、音声合成、コード、画像理解、推論などの用途から候補を探せます。READMEにはプロバイダー表、機械可読JSON、OpenAIカタログ形式のエンドポイント、RSS/Atomフィード、Agent Skillへの案内があります。

## 目的・背景

- READMEは、成果物を作るために使える推論環境をまとめることを目的としており、チャットだけで完結する無料枠は対象外と説明しています。READMEの2026-12-21時点の表示は52プロバイダー・391モデルです。

## 依存関係

- READMEにプロジェクト全体の依存関係の記載はありません。Agent Skillの導入例ではcurlを使います。

## 実行条件

- 一覧にはAPIキー、CLIログイン、サービスに組み込まれた推論など複数のアクセス方式が記載されています。各プロバイダーの登録条件、無料枠、制限は個別に異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのプロバイダー表または https://freeinference.dev のインタラクティブサイトで候補を確認します。機械可読データは https://freeinference.dev/data/providers.json、カタログ形式の一覧は `GET https://freeinference.dev/v1/models`、更新通知は https://freeinference.dev/feed.xml から参照できます。利用前に各プロバイダーの現行条件を確認してください。

## 変更履歴

- 2026-12-22: 初回登録
