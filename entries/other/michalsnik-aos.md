---
name: "AOS (Animate on Scroll)"
genre: "other"
url: "https://github.com/michalsnik/aos"
repo: "michalsnik/aos"
license: "MIT"
stars: 28049
language: "JavaScript"
created: "2015-07-09"
updated: "2024-03-26"
forks: 2620
open_issues: 376
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1465
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは aos@next 向けです。READMEは安定版v2を別ページに案内しており、v2での仕様や手順はこの資料から確認していません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/RealMarvelX/status/2130687026361967029"]
fetched_at: "2026-12-28T23:50:31.648373+00:00"
---

# AOS (Animate on Scroll)

## 出来ること

- スクロール位置に応じてHTML要素にアニメーションを適用できます。READMEには、要素ごとの遅延・継続時間・イージング・トリガー位置の指定、独自アニメーションやイージングの追加、外部CSSアニメーションライブラリとの連携、アニメーション時のイベント通知が記載されています。

## 目的・背景

- ページ内の要素をスクロールに合わせて動かすためのライブラリです。READMEでは組み込みアニメーションに加えて、CSSによる独自アニメーションや外部ライブラリとの連携方法も紹介しています。

## 依存関係

- READMEの基本導入例はCSSとJavaScriptの配信ファイルを読み込みます。パッケージマネージャー経由では `aos@next` を追加します。ビルド環境でスタイルを読み込む場合はスタイルローダー等の設定が必要とされています。

## 実行条件

- READMEはWebページでの利用を説明しています。npmまたはYarnでの導入例があり、Parcelではそのまま動作するとREADMEに記載されています。対応ブラウザーやOSの一覧は添付READMEで確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ページの`<head>`にAOSのCSSを追加します。2. `</body>`直前にAOSのJavaScriptを読み込み、`AOS.init()`を呼び出します。3. アニメーションしたい要素に`data-aos="fade-in"`などの属性を設定します。個別の設定は`data-aos-delay`、`data-aos-duration`、`data-aos-easing`等で指定できます。

## 変更履歴

- 2026-12-29: 初回登録
