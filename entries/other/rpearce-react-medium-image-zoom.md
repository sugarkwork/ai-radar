---
name: "react-medium-image-zoom"
genre: "other"
url: "https://github.com/rpearce/react-medium-image-zoom"
repo: "rpearce/react-medium-image-zoom"
stars: 2125
forks: 100
open_issues: 1
size_kb: 136006
language: "TypeScript"
created: "2016-07-13"
updated: "2026-12-25"
archived: false
license: "BSD-3-Clause"
commits_30d: 45
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136417633658642618"]
fetched_at: "2026-12-26T00:11:48.467563+00:00"
---

# react-medium-image-zoom

## 出来ること

- Reactの画像などをクリックして拡大表示する機能を提供する。READMEには<img>、<picture>、<figure>、SVG、background-imageを使った要素への対応、拡大時のカスタムモーダル、制御コンポーネント、スワイプによる縮小、アクセシビリティ対応が記載されている。

## 目的・背景

- Medium.comに着想を得た画像ズーム機能をReactアプリに組み込むためのライブラリ。

## 依存関係

- READMEでは依存パッケージなしと説明されている。

## 実行条件

- React向け。<dialog>要素とResizeObserverが必要で、パッケージのビルドターゲットはES2021。古い実行環境を対象にする場合は、利用側のビルドシステムを通すようREADMEに記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install --save react-medium-image-zoom で導入し、react-medium-image-zoom と react-medium-image-zoom/dist/styles.css を読み込む。画像を <Zoom> で囲み、alt、src、width などを指定する。READMEのQuickstartにReactコンポーネント例が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
