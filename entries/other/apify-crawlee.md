---
name: "Crawlee"
genre: "other"
url: "https://github.com/apify/crawlee"
repo: "apify/crawlee"
stars: 26814
forks: 1816
open_issues: 113
size_kb: 184301
language: "TypeScript"
created: "2016-08-26"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:25:59.723004+00:00"
---

# Crawlee

## 出来ること

- HTTPとヘッドレスブラウザーを共通インターフェースで操作し、URLをキューに追加してデータを保存できる。READMEは再試行、プロキシローテーション、セッション管理も提供すると説明している。

## 目的・背景

- WebページやAPIからのデータ収集を自動化するライブラリ。収集処理やエラー処理を設定できる。サイト側のボット検知を回避できるというREADMEの主張について、成功率や適用範囲は確認できない。

## 依存関係

- PlaywrightCrawlerの手動導入例ではcrawleeとplaywrightを別々にインストールする。

## 実行条件

- Node.js 22.15以上。既定の保存先は作業ディレクトリ内の ./storage。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx crawlee create my-crawler` を実行し、Getting started exampleを選択する。
2. `cd my-crawler` で移動する。
3. `npm start` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
