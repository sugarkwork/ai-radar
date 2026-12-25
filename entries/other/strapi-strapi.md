---
name: "Strapi"
genre: "other"
url: "https://github.com/strapi/strapi"
flags: ["unverified"]
risk_notes: "ライセンスの名称・適用範囲は添付READMEだけでは確定できない。OS、Node.js、データベースの対応バージョンはREADME内に記載がない。Docker公式イメージは提供されていないとREADMEに明記されている。 GitHub APIでライセンスを確認できていません。"
repo: "strapi/strapi"
stars: 73652
forks: 9976
open_issues: 532
size_kb: 909368
language: "TypeScript"
created: "2015-09-30"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136175080149602639"]
fetched_at: "2026-12-25T05:18:19.888607+00:00"
---

# Strapi

## 出来ること

- Strapiはセルフホスト可能なヘッドレスCMS。Content-Type Builderでコンテンツ構造を視覚的に設計し、REST・GraphQL APIを生成できる。権限管理、メディアライブラリ、国際化、下書き・公開管理を備え、管理画面やプラグインを拡張できる。

## 目的・背景

- Webサイトやアプリのコンテンツ管理と配信APIをまとめて構築するための基盤。READMEではリクエスト処理を Routes → Middlewares → Controllers → Services の構成で説明している。

## 依存関係

- READMEはJavaScript／TypeScriptベースと説明している。データベースの選択肢としてSQLite、PostgreSQL、MySQL、MariaDBを挙げている。Node.jsの対応バージョンは添付READMEでは不明。

## 実行条件

- セルフホストまたはStrapi Cloudで利用できる。OS・Node.js・データベースの詳細要件はREADMEからリンクされた要件文書を参照する構成。公式Dockerイメージは提供されず、Docker利用時はプロジェクトからイメージを構築する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartは `npx create-strapi@latest my-project` を実行して新規プロジェクトを生成する手順。Docker構成が必要な場合、READMEはコミュニティCLIの `npx @strapi-community/dockerize@latest` による Dockerfile と docker-compose.yml の生成を案内している。

## 変更履歴

- 2026-12-25: 初回登録
