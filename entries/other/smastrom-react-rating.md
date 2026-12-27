---
name: "React Rating"
genre: "other"
url: "https://github.com/smastrom/react-rating"
repo: "smastrom/react-rating"
license: "MIT"
stars: 380
language: "TypeScript"
created: "2022-05-01"
updated: "2026-06-06"
forks: 7
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 642
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2137043656989114782"]
fetched_at: "2026-12-27T18:58:24.614301+00:00"
---

# React Rating

## 出来ること

- Reactアプリに評価入力・表示用コンポーネントを追加できる。READMEには、SVG形状の利用、評価形状・色のカスタマイズ、半分塗り、読み取り専用表示、React Hook Formとの連携、SSR、RTL対応が機能として記載されている。

## 目的・背景

- ショッピングアプリなどの評価表示・入力に使える既成コンポーネントを紹介する投稿で、対象は星評価用のReactコンポーネント。

## 依存関係

- READMEは依存関係ゼロと説明している。導入にはReactプロジェクトとpnpm、Yarn、npmのいずれかを使う。

## 実行条件

- Reactアプリで利用する。READMEにはNext.js（App Router／Pages Router）、Remix、Gatsby、Viteの導入例がある。対応OSやReactの最低バージョンは、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pnpm add @smastrom/react-rating`（または`yarn add`、`npm i`）でインストールする。
2. `import { Rating } from '@smastrom/react-rating'` と `import '@smastrom/react-rating/style.css'` を読み込む。
3. React stateを用意し、`<Rating value={rating} onChange={setRating} />` として配置する。コンポーネントが親コンテナ幅いっぱいに広がるため、READMEは`maxWidth`の指定を案内している。

## 変更履歴

- 2026-12-27: 初回登録
