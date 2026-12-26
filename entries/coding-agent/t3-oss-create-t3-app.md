---
name: "create-t3-app"
genre: "coding-agent"
url: "https://github.com/t3-oss/create-t3-app"
repo: "t3-oss/create-t3-app"
license: "MIT"
stars: 29279
language: "TypeScript"
created: "2022-05-24"
updated: "2025-12-13"
forks: 1559
open_issues: 139
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8482
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:15:13.491298+00:00"
---

# create-t3-app

## 出来ること

- 対話式CLIで、Next.jsを使うフルスタックかつ型安全なアプリの構成を生成する。Next.js、tRPC、Tailwind CSS、TypeScript、Prisma、Drizzle、NextAuth.jsを構成要素として挙げ、各要素を任意に選べるとしている。

## 目的・背景

- T3 Stackの考え方に沿って、必要なライブラリを選びながらアプリの初期構成を整えるためのCLI。READMEでは、すべてを含むテンプレートではなく、用途に応じて利用者が追加ライブラリを用意する設計と説明している。

## 依存関係

- READMEは生成対象のスタックとしてNext.js、tRPC、Tailwind CSS、TypeScript、Prisma、Drizzle、NextAuth.jsを列挙している。CLI自体の依存関係の詳細は、添付READMEには記載がない。

## 実行条件

- README記載の開始コマンドはnpm、yarn、pnpm、bunに対応。いずれもコマンド実行後に表示される質問に回答して構成を選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmなら `npm create t3-app@latest`、yarnなら `yarn create t3-app`、pnpmなら `pnpm create t3-app@latest`、bunなら `bun create t3-app@latest` を実行し、CLIの質問に回答する。

## 変更履歴

- 2026-12-26: 初回登録
