---
name: "Documenso"
genre: "other"
url: "https://github.com/documenso/documenso"
repo: "documenso/documenso"
stars: 16244
forks: 3671
open_issues: 296
size_kb: 287521
language: "TypeScript"
created: "2023-03-12"
updated: "2027-01-01"
archived: false
license: "AGPL-3.0"
commits_30d: 18
commits_90d: 84
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2139055301710229997"]
fetched_at: "2027-01-01T21:20:42.610062+00:00"
---

# Documenso

## 出来ること

- 文書へのデジタル署名を扱う。READMEはDocuSignのオープンソース代替と説明し、セルフホストまたはdocumenso.comでの利用を案内している。

## 目的・背景

- 署名サービスへの信頼性や運用の透明性を重視し、セルフホストと内部実装の確認を可能にすることを目指すとREADMEに記載されている。

## 依存関係

- 技術スタックとしてTypeScript、React Router v7、Hono、Prisma、Postgresなどを掲載。ローカル開発ではNode.js v24以上が必要で、READMEのクイックスタートはDockerとdocker-composeの導入を前提としている。

## 実行条件

- ローカル開発の簡易手順は、リポジトリをcloneし、.envを用意してnpm run dx、続けてnpm run devを実行する。npm run dxはPostgresデータベースとInbucketメールサーバーをDockerコンテナで起動すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用の最短手順は、Node.js v24以上とDocker/docker-composeを用意し、リポジトリをclone、.env.exampleを元に.envを作成してから、ルートでnpm run dx、npm run devを実行する。

## 変更履歴

- 2027-01-01: 初回登録
