---
name: "Tegaki"
genre: "other"
url: "https://github.com/gkurt/tegaki"
repo: "gkurt/tegaki"
license: "MIT"
stars: 3403
language: "TypeScript"
created: "2026-03-28"
updated: "2026-11-05"
forks: 140
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 48513
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:31:40.784661+00:00"
---

# Tegaki

## 出来ること

- フォントの字形から、文字をストロークごとに描くアニメーションSVGを生成する。README記載のCLIはSVGを出力し、loop（既定）、once、staticのモード、フォント・サイズ・色などを指定できる。React、Svelte、Vue、SolidJS、Astro、Vanilla JS、Web Components向けの利用方法も示されている。

## 目的・背景

- 手作業でパスを作成せず、フォントを選んで手書き風アニメーションを作ることを目的とする。

## 依存関係

- READMEにはCLIのテキスト整形にHarfbuzzのWASM版を使用すると記載されている。

## 実行条件

- Node.js/npm環境でnpm install tegakiまたはnpx tegakiを使う。CLIの出力形式はSVG。PNG、GIF、WebMは対話型Studioを利用する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install tegakiで導入し、ReactではTegakiRendererにフォントと文字列を渡す。CLIの場合は npx tegaki "Tegaki is awesome" を実行してSVGを生成する。

## 変更履歴

- 2026-12-04: 初回登録
