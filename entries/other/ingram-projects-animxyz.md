---
name: "AnimXYZ"
genre: "other"
url: "https://github.com/ingram-projects/animxyz"
repo: "ingram-projects/animxyz"
license: "MIT"
stars: 2510
language: "CSS"
created: "2020-05-03"
updated: "2026-11-20"
forks: 61
open_issues: 42
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 5936
archived: false
flags: []
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2121631245037682817"]
fetched_at: "2026-12-15T20:26:12.921908+00:00"
---

# AnimXYZ

## 出来ること

- 公式READMEは、CSS変数を使ってWebサイト向けのアニメーションを作成・カスタマイズ・組み合わせられると説明しています。例として、`xyz-in`と`xyz="fade up big"`を使ったフェードインと縮小の指定、および`xyz-out`による逆方向のアニメーションを掲載しています。

## 目的・背景

- READMEは、キーフレームを書かずに多様なアニメーションを作成し、要素の動きを制御できると説明しています。

## 依存関係

- READMEに記載された導入方法は、npmまたはYarnでの`@animxyz/core`の追加、WebpackプロジェクトでのCSS import、SASSからのimport、jsDelivr CDNのCSS読み込みです。VueまたはReactでは対応コンポーネントの利用を推奨しています。

## 実行条件

- READMEにある例では、HTML要素にAnimXYZのクラスと`xyz`属性を指定します。Webpackでimportする場合は`css-loader`を使うプロジェクトであることが条件として記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmの場合は`npm install @animxyz/core`、Yarnの場合は`yarn add @animxyz/core`で追加します。WebpackプロジェクトではJavaScriptから`import '@animxyz/core'`を実行します。CDNを使う場合は、HTMLの`<head>`に`<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@animxyz/core">`を追加します。

## 変更履歴

- 2026-12-15: 初回登録
