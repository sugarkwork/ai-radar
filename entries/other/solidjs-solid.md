---
name: "SolidJS"
genre: "other"
url: "https://github.com/solidjs/solid"
flags: ["unverified"]
risk_notes: "READMEの手順はSolid 2.0向け。元投稿の npm init solid@latest は添付READMEの手順には記載されていない。1.xは別ブランチと専用手順を使用する。"
repo: "solidjs/solid"
stars: 37282
forks: 1268
open_issues: 79
size_kb: 49485
language: "TypeScript"
created: "2018-04-24"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2123623618705809905"]
fetched_at: "2026-12-25T08:23:32.480156+00:00"
---

# SolidJS

## 出来ること

- JSXを実DOM操作にコンパイルし、状態に依存する箇所を更新するUIを構築できる。非同期処理、SSR、ハイドレーション、カスタムレンダラーも提供する。

## 目的・背景

- 細粒度リアクティビティによるUI構築ライブラリ。AI支援でSolid 2.0のコードを書く際は、READMEが案内するSKILL.md、CHEATSHEET.md、移行ガイドを参照する。

## 依存関係

- 新規プロジェクトのREADME手順ではnpxとnpmを使用する。既存Viteプロジェクトへの追加例ではsolid-js、@solidjs/web、vite、@solidjs/vite-pluginを使用する。

## 実行条件

- READMEの新規作成例ではテンプレートを取得し、npm install後にnpm run devを実行する。Node.jsの最低バージョンと対応OSは添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの2.0向け手順に従う。
```sh
npx degit solidjs/templates/solid-v2/basic my-app
cd my-app
npm install
npm run dev
```

## 変更履歴

- 2026-12-25: 初回登録
