---
name: "Solid Glass"
genre: "other"
url: "https://github.com/deeplethe/solid-glass"
repo: "deeplethe/solid-glass"
license: "MIT"
stars: 1558
language: "TypeScript"
created: "2026-10-12"
updated: "2026-10-31"
forks: 68
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 92
size_kb: 17604
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:19:27.009510+00:00"
---

# Solid Glass

## 出来ること

- ガラス調の見た目を与えるCSSテーマと、Solid Glass独自のReactコンポーネントをshadcn/uiプロジェクトに追加できる。READMEは、テーマがshadcn/uiコンポーネントの`data-slot`属性や既存クラスを使い、コンポーネント側の変更なしで適用できると説明している。

## 目的・背景

- READMEによると、応答のストリーミング、エージェントの作業状況、人の判断待ちなど、情報が変化し続けるAIアプリケーション向けのUIを想定している。中立的な面や奥行きで情報を整理し、色や動きをフィードバックに使う設計方針を掲げている。

## 依存関係

- README記載の導入前提はReact 19、Tailwind CSS 4、Base UIコンポーネントを使うshadcn/uiプロジェクト。テーマCSSをTailwindおよびshadcnのスタイルシートより後にimportする。

## 実行条件

- READMEにある開発・ビルド手順は、リポジトリを取得した環境で`npm install`、`npm run dev`、`npm run build`、`npm run typecheck`を実行するもの。環境変数`SOLID_GLASS_ORIGIN`と`SOLID_GLASS_BASE`で配信元とベースパスを指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、React 19・Tailwind CSS 4・Base UIのshadcn/uiプロジェクトを用意し、`npx shadcn@latest add deeplethe/solid-glass/solid-glass`でスタイルを追加する。TailwindとshadcnのCSSの後に`./solid-glass.css`をimportし、shadcn初期化時に作成された`:root`と`.dark`の色変数を削除する。独自コンポーネントは`npx shadcn@latest add deeplethe/solid-glass/status-glyph`の形式で追加できる。

## 変更履歴

- 2026-12-28: 初回登録
