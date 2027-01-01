---
name: "Lightdash"
genre: "other"
url: "https://github.com/lightdash/lightdash"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは添付READMEに記載がなく、測定値でも不明。セルフホスト版のEnterprise機能にはライセンスキーが必要とREADMEにあるが、利用条件の詳細は不明。 GitHub APIでライセンスを確認できていません。"
repo: "lightdash/lightdash"
stars: 6310
forks: 818
open_issues: 1074
size_kb: 1168502
language: "TypeScript"
created: "2021-03-19"
updated: "2027-01-01"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137603039166951625"]
fetched_at: "2027-01-01T22:28:55.966869+00:00"
---

# Lightdash

## 出来ること

- Lightdashは、メトリクス、ダッシュボード、AIエージェント、データアプリをコンテキストレイヤーから提供するBIプラットフォーム。READMEでは、メトリクスや権限などを定義し、ダッシュボード、AIエージェント、埋め込み分析などで利用できると説明している。

## 目的・背景

- READMEによると、信頼できるメトリクス、結合、権限、ビジネスロジック、キャッシュを一元定義し、分析変更をGit、プルリクエスト、CIで確認・公開することを目指す。

## 依存関係

- README記載の構成はTypeScriptモノレポ。フロントエンドにReact、Mantine、Vite、TanStack Query、バックエンドにNode.js、Express、TSOA、Knex、PostgreSQLを使用。データウェアハウス接続先としてBigQuery、Snowflake、Redshift、Databricks、Postgres、Trino、ClickHouseなどを挙げている。個別構成で必要な依存関係の詳細はREADMEの記載範囲外。

## 実行条件

- READMEではLightdash CloudまたはDocker／Kubernetesによるセルフホストを案内している。セルフホストの本番運用にはproduction deployment checklistを参照するよう記載。セルフホスト版のEnterprise機能にはライセンスキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセルフホスト案内から、DockerまたはKubernetesで起動する。ローカル開発の場合は `git clone https://github.com/lightdash/lightdash.git`、`cd lightdash`、`./scripts/install.sh`。エージェントを使う例として `lightdash install-skills`、`lightdash preview`、`lightdash validate` が掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
