---
name: "KaTeX"
genre: "other"
url: "https://github.com/KaTeX/KaTeX"
repo: "KaTeX/KaTeX"
license: "MIT"
stars: 20638
language: "TypeScript"
created: "2013-07-05"
updated: "2026-12-25"
forks: 1378
open_issues: 417
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 34
size_kb: 94632
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136417633658642618"]
fetched_at: "2026-12-26T00:03:34.595471+00:00"
---

# KaTeX

## 出来ること

- TeX数式をWeb向けに描画するJavaScriptライブラリ。DOM要素へ描画する`katex.render`と、サーバー側レンダリング向けにHTML文字列を生成する`katex.renderToString`を提供します。

## 目的・背景

- READMEは、同期的に描画でき、ページの再レイアウトを必要としないこと、ブラウザーや実行環境によらず同じ出力を生成できることを特徴として説明しています。READMEによる説明であり、独立した性能測定結果ではありません。

## 依存関係

- READMEでは依存関係なしと説明されています。描画にはCSSとフォントファイルも必要です。

## 実行条件

- HTML5 doctypeの使用が必要です。READMEはChrome、Safari、Firefox、Opera、Edgeとの互換性を記載しています。ブラウザーで使う場合はJavaScript、CSS、フォントを読み込みます。サーバー側で全て描画する場合、クライアント側JavaScriptは不要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのスターターテンプレートに従い、KaTeXのCSSとJavaScript、必要に応じて自動レンダリング拡張を読み込みます。数式をDOM要素へ描画するには`katex.render(tex, element, options)`を、HTML文字列として生成するには`katex.renderToString(tex, options)`を呼び出します。

## 変更履歴

- 2026-12-26: 初回登録
