---
name: "PixiJS Filters"
genre: "3d-motion"
url: "https://github.com/pixijs/filters"
repo: "pixijs/filters"
stars: 1172
forks: 188
open_issues: 47
size_kb: 9356
language: "TypeScript"
created: "2016-02-28"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:40:47.961685+00:00"
---

# PixiJS Filters

## 出来ること

- PixiJS向けのフィルターを提供する。READMEには BloomFilter、MotionBlurFilter、GlowFilter、GlitchFilter、PixelateFilter などが掲載され、各フィルターのデモへのリンクがある。

## 目的・背景

- PixiJSの描画にぼかし、発光、色調整などの視覚効果を加えるためのライブラリ。公式デモでフィルターを対話的に試せるとREADMEは説明している。

## 依存関係

- PixiJSのバージョンに対応するメジャー版を選ぶ。PixiJS v5.x は Filters v3.x、v6.x は v4.x、v7.x は v5.x、v8.x は v6.x。

## 実行条件

- READMEはnpm、CDN、リリースのバンドルによる導入を案内している。OS固有の条件や性能の保証は取得済みREADMEには記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PixiJSとFiltersの互換性表を確認する。
2. npmで `npm install pixi-filters` を実行する。既存のPixiJSに合わせる場合は対応するメジャー版を指定する。
3. CDN利用時はREADME掲載の `https://cdn.jsdelivr.net/npm/pixi-filters@latest/dist/browser/pixi-filters.min.js` をscriptタグで読み込む方法もある。
4. https://pixijs.io/filters/examples/ でフィルターのデモを参照する。

## 変更履歴

- 2026-12-22: 初回登録
