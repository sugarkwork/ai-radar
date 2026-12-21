---
name: "react-spline"
genre: "3d-motion"
url: "https://github.com/splinetool/react-spline"
repo: "splinetool/react-spline"
license: "MIT"
stars: 1442
language: "TypeScript"
created: "2021-11-19"
updated: "2026-11-05"
forks: 85
open_issues: 43
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 4032
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134743640983408765"]
fetched_at: "2026-12-21T03:25:22.345510+00:00"
---

# react-spline

## 出来ること

- SplineのシーンをReactサイトに埋め込み、読み込み後にオブジェクトを名前またはIDで取得して位置を変更できます。Spline Editorで設定したイベントのリスナーをReactコンポーネントに付けたり、refからイベントを発火したりする例もREADMEにあります。

## 目的・背景

- Splineで作成した3DシーンをReactサイトから利用するためのライブラリです。READMEはNext.js用のimportと、読み込み中に自動生成されたぼかしプレースホルダーをサーバー側で表示する方法も説明しています。

## 依存関係

- READMEのインストール例は `@splinetool/react-spline` と `@splinetool/runtime` を追加します。

## 実行条件

- READMEの利用例はReactアプリを前提とし、シーンURLを `<Spline scene="..." />` に渡します。Next.jsでは `@splinetool/react/next` のimport例が記載されています。個別のバージョン要件や対応OSはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Spline EditorでExport→Code→Reactを選び、表示されたシーンURLを取得します。READMEの例に従い `yarn add @splinetool/react-spline @splinetool/runtime` または `npm install @splinetool/react-spline @splinetool/runtime` を実行し、`@splinetool/react-spline` から `Spline` をimportして `<Spline scene="シーンURL" />` をReactコンポーネントに置きます。READMEはCORS問題がある場合、Splineのcode export panelから `.splinecode` をダウンロードしてセルフホストする手順も案内しています。

## 変更履歴

- 2026-12-21: 初回登録
