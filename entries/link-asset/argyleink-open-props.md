---
name: "Open Props"
genre: "link-asset"
url: "https://github.com/argyleink/open-props"
repo: "argyleink/open-props"
stars: 5634
forks: 226
open_issues: 78
size_kb: 55576
language: "HTML"
created: "2021-09-03"
updated: "2026-10-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2134024150255649175"]
fetched_at: "2026-12-23T10:21:25.324126+00:00"
---

# Open Props

## 出来ること

- 色、グラデーション、影、縦横比、タイポグラフィ、アニメーションなどのCSS変数を利用できる。CDN経由のCSSやFigma・Style Dictionary向けデザイントークンも提供する。

## 目的・背景

- Web UIのスタイル設計に再利用可能なCSS変数を提供する。投稿ではLucideとの併用を紹介しているが、Lucideは別プロジェクト。投稿の変数数やタイポグラフィ数はREADMEでは確認できない。

## 依存関係

- READMEは生成・ビルドにnpmコマンドを使用する。CDN利用時の追加依存関係はREADMEに記載がない。

## 実行条件

- CDNのCSS URLが公開されている。開発用コマンドにはnpmを使用する。対応OSやNode.jsのバージョン要件はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCDN欄から https://unpkg.com/open-props を参照し、スタイルシートとして読み込む。生成物を作る場合はリポジトリで `npm run gen:op` を実行する。READMEのテスト手順は `npm run build && npm run bundle`、続いて `npm test`。

## 変更履歴

- 2026-12-23: 初回登録
