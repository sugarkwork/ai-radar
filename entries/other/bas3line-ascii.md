---
name: "ascii.rest"
genre: "other"
url: "https://github.com/bas3line/ascii"
repo: "bas3line/ascii"
license: "MIT"
stars: 1421
language: "TypeScript"
created: "2026-10-07"
updated: "2026-12-21"
forks: 85
open_issues: 6
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 100
size_kb: 3564
archived: false
flags: ["unverified"]
risk_notes: "作品数は投稿文で242、確認したREADMEで245と記載が異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122487381140078959"]
fetched_at: "2026-12-22T10:24:55.203229+00:00"
---

# ascii.rest

## 出来ること

- WebページにアニメーションASCII作品を表示するTypeScriptライブラリ。READMEはReact、Next.js、Astro、素のHTML向けの利用方法を掲載し、色付きのシーン、ローダー、チャート、ロゴ、図形などを例示している。README記載の作品数は245。

## 目的・背景

- 作者は、Markdownやターミナル風の静かなWebデザインに動きを加える目的で作ったと説明している。

## 依存関係

- npmパッケージとして利用する場合は `ascii.rest` をインストールする。READMEにはビルド手順なしでHTMLタグから読み込む方法も掲載されている。

## 実行条件

- README記載の利用先はReact、Next.js、Astro、または素のHTML。React/Next.jsの `Ascii` と `Banner` はクライアントコンポーネントと説明されている。HTMLでは `https://ascii.rest/ascii.js` をmodule scriptとして読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで使う場合は `npm install ascii.rest` を実行する。素のHTMLでは `<script type="module" src="https://ascii.rest/ascii.js"></script>` を読み込み、`<ascii-art piece="donut"></ascii-art>` を置く。Reactでは `import { Ascii } from "ascii.rest/react"` と `import { donut } from "ascii.rest/pieces"` を使い、`<Ascii piece={donut} />` と記述する。

## 変更履歴

- 2026-12-22: 初回登録
