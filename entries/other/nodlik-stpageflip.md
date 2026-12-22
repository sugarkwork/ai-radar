---
name: "StPageFlip"
genre: "other"
url: "https://github.com/Nodlik/StPageFlip"
repo: "Nodlik/StPageFlip"
stars: 930
forks: 199
open_issues: 48
size_kb: 13435
language: "TypeScript"
created: "2020-05-16"
updated: "2024-01-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:48:15.309593+00:00"
---

# StPageFlip

## 出来ること

- 画像をcanvas上に表示する方法と、HTML要素をページとして読み込む方法がREADMEに記載されています。ページめくり、縦横表示の切り替え、イベント処理などに対応するとREADMEは説明しています。

## 目的・背景

- ページめくり効果を作成するJavaScriptライブラリです。

## 依存関係

- READMEには依存関係なしと記載されています。

## 実行条件

- READMEの利用例はJavaScriptとHTMLを使います。npmパッケージとしてインストールする方法と、ブラウザー用スクリプトを読み込む方法が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `page-flip` をインストールし、`PageFlip` を読み込みます。HTML要素を用意し、`new PageFlip(element, { width: 400, height: 600 })` のように幅と高さを指定して初期化した後、`loadFromHtml(...)` でページ要素を読み込みます。画像を使う場合は `loadFromImages([...])` を使います。

## 変更履歴

- 2026-12-22: 初回登録
