---
name: "SandDance"
genre: "other"
url: "https://github.com/microsoft/SandDance"
repo: "microsoft/SandDance"
license: "MIT"
stars: 7167
language: "TypeScript"
created: "2018-11-05"
updated: "2026-12-05"
forks: 581
open_issues: 99
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 27
size_kb: 72435
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/dextune/status/2121048399386464635"]
fetched_at: "2026-12-09T03:44:26.400621+00:00"
---

# SandDance

## 出来ること

- データベースの各行を画面上のマークに対応させるユニット可視化で、データを視覚的に探索・提示する。ビュー間の滑らかなアニメーション遷移により、操作中も文脈を保ちやすいとREADMEは説明している。WebアプリやAzure Data Studio、VS Codeなどで利用でき、独自のJavaScriptアプリ向けに可視化キャンバス、Reactコンポーネント、iframeで埋め込むExplorerを提供する。

## 目的・背景

- データを理解し、データに基づく説明や意思決定を支援するための可視化ツール。Microsoft Research VIDA Groupが作成したとREADMEに記載されている。

## 依存関係

- オープンソースライブラリを利用し、チャートレイアウトにVegaを使用する。

## 実行条件

- アニメーションにはWebGL2対応ブラウザーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のWebアプリ（https://microsoft.github.io/SandDance/app/）を開いて試す。独自のJavaScriptアプリへの組み込みはsanddance、sanddance-react、sanddance-explorer、sanddance-embed各コンポーネントのREADMEを参照する。

## 変更履歴

- 2026-12-09: 初回登録
