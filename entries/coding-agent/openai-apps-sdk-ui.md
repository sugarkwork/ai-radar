---
name: "Apps SDK UI"
genre: "coding-agent"
url: "https://github.com/openai/apps-sdk-ui"
repo: "openai/apps-sdk-ui"
license: "MIT"
stars: 1100
language: "TypeScript"
created: "2025-10-31"
updated: "2026-05-20"
forks: 147
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3278
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/awe0_io/status/2121216728403427675"]
fetched_at: "2026-12-11T05:56:47.655769+00:00"
---

# Apps SDK UI

## 出来ること

- ChatGPT apps 向けの軽量なデザインシステム。React コンポーネント、Tailwind 4 用のデザイントークン、ダークモード・レスポンシブレイアウト用ユーティリティを提供するとREADMEに記載されています。

## 目的・背景

- Apps SDK を使って ChatGPT 内で一貫した体験を構築するためのデザインシステムとして説明されています。

## 依存関係

- READMEのPrerequisitesでは React 18 または 19、および Tailwind 4 が必要とされています。

## 実行条件

- READMEのInstallationにある手順では、npmでパッケージを導入し、アプリのグローバルCSSでTailwindとApps SDK UIのCSSを読み込み、Tailwindのスキャン対象にパッケージを追加します。実行にはReact 18または19とTailwind 4が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `npm install @openai/apps-sdk-ui` を実行。グローバルCSSの先頭に `@import "tailwindcss";`、`@import "@openai/apps-sdk-ui/css";`、`@source "../node_modules/@openai/apps-sdk-ui";` を追加し、コンポーネントを描画する前にそのCSSをインポートします。ルーターリンクを使う場合は `AppsSDKUIProvider` を任意で設定できます。

## 変更履歴

- 2026-12-11: 初回登録
