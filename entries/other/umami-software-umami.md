---
name: "Umami"
genre: "other"
url: "https://github.com/umami-software/umami"
repo: "umami-software/umami"
license: "MIT"
stars: 41037
language: "TypeScript"
created: "2020-07-17"
updated: "2026-12-24"
forks: 8920
open_issues: 197
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 36240
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるAIエージェント構成やUmamiとの連携方法は、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2123691501301489809"]
fetched_at: "2026-12-25T17:36:49.442436+00:00"
---

# Umami

## 出来ること

- Webサイトやプロダクトの分析を行うオープンソースのプラットフォーム。READMEでは、獲得、行動、コンバージョン、継続率の把握を用途として挙げている。

## 目的・背景

- READMEは、Cookieを使わないプライバシー重視の分析を掲げ、セルフホストまたはクラウドで利用できるとしている。

## 依存関係

- ソースからのインストール要件としてNode.js 20.19以上（22 LTS推奨）とPostgreSQL 12.14以上が記載されている。

## 実行条件

- `.env`に`DATABASE_URL`と`APP_SECRET`を設定してビルド後、`pnpm run start`で起動する手順がREADMEにある。DockerイメージとDocker Composeによる導入方法も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソース導入手順は、リポジトリをcloneし、`pnpm install`、`.env`の設定、`pnpm run build`、`pnpm run start`の順。初回ビルド時にDBテーブルと初期ログインユーザーが作成され、サインイン後にパスワード変更が必要と記載されている。

## 変更履歴

- 2026-12-25: 初回登録
