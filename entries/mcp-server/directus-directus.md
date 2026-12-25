---
name: "Directus"
genre: "mcp-server"
url: "https://github.com/directus/directus"
license: "unknown"
flags: ["unverified"]
risk_notes: "GitHubのライセンス識別値はunknown。READMEはMSCL 1.0と無料利用条件を明記しており、元投稿のopen-sourceという表現についてはOSI承認を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "directus/directus"
stars: 39444
forks: 5017
open_issues: 335
size_kb: 458077
language: "TypeScript"
created: "2012-12-12"
updated: "2026-12-22"
archived: false
commits_30d: 42
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136175080149602639"]
fetched_at: "2026-12-25T05:18:22.150901+00:00"
---

# Directus

## 出来ること

- SQLデータベースからREST・GraphQL APIと管理画面を提供する。READMEによると、MCP対応ツールからの接続、フィールド単位の権限制御、拡張エンドポイントやフックに対応する。AIアシスタントによるコンテンツ作成・翻訳・ワークフロー実行も説明されている。

## 目的・背景

- 既存のSQLデータベースに管理画面とAPIを追加し、開発者がスキーマとアクセス権を管理しながら、利用者やAIエージェントがデータを扱えるようにする。

## 依存関係

- READMEはPostgreSQL、MySQL、MariaDB、MS SQL、SQLite、OracleDB、CockroachDBを対応例として挙げる。Railwayの配置例ではPostgreSQL、Redis、S3互換ストレージを使用する。一般的な必須依存関係の全容はREADMEに記載されていない。

## 実行条件

- ローカル、自前のインフラ、Directus Cloudでの稼働を案内している。年商500万ドル未満かつ従業員50人未満の組織向けにOpen Innovation Grantがあり、閾値を超える組織が高度・エンタープライズ機能を使う場合は商用ライセンスが必要とREADMEは説明する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Deploy on Railway」から公式配置テンプレートを開く。READMEによるとPostgreSQL、Redis、S3互換ストレージが構成される。セルフホストの詳細は公式ドキュメントを参照する。

## 変更履歴

- 2026-12-25: 初回登録
