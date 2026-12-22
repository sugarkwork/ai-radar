---
name: "Loaders.css"
genre: "other"
url: "https://github.com/ConnorAtherton/loaders.css"
repo: "ConnorAtherton/loaders.css"
license: "unknown"
stars: 10212
language: "CSS"
created: "2015-02-20"
updated: "2023-05-03"
forks: 1180
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 328
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134937735714730399"]
fetched_at: "2026-12-22T19:38:13.140570+00:00"
---

# Loaders.css

## 出来ること

- CSSだけで作られたローディングアニメーション集。READMEは、描画やレイアウト計算の負荷を避けるため各アニメーションで使うCSSプロパティを限定していると説明しています。

## 目的・背景

- ページ読み込み中などに表示するローディングアニメーションを利用できます。READMEには、CSSアニメーションと変形のブラウザー対応情報が記載されています。

## 依存関係

- 標準利用では `loaders.min.css` を読み込みます。jQuery向けの任意のヘルパーを使う場合は、jQueryと `loaders.css.js` も読み込みます。

## 実行条件

- READMEは主要ブラウザーの最近のバージョンとIE9以降をサポートすると記載し、例としてIE 11、Firefox 36、Chrome 41、Safari 8を挙げています。autoprefixerは適用されていないとの注記があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i --save loaders.css` または `bower install loaders.css` で導入します。
2. `loaders.min.css` を読み込みます。
3. 要素にアニメーションクラスを付け、アニメーションに必要な数の子 `div` を入れます。例: `<div class="loader-inner ball-pulse"></div>`。
4. 色は対象の子要素にCSSを追加して変更できます。サイズは `transform: scale(0.5, 0.5)` のような2Dスケールで調整できます。

## 変更履歴

- 2026-12-22: 初回登録
