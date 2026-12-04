---
name: "opentype.js"
genre: "other"
url: "https://github.com/opentypejs/opentype.js"
repo: "opentypejs/opentype.js"
license: "MIT"
stars: 5053
language: "JavaScript"
created: "2013-09-27"
updated: "2026-08-08"
forks: 564
open_issues: 213
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8982
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:38:33.916868+00:00"
---

# opentype.js

## 出来ること

- WOFF、OTF、TTFフォントを読み込み、テキストからベジェパスを生成できます。カーニング、合字、TrueTypeヒンティング、絵文字やSVG・COLR/CPALのカラーグリフなどを扱い、Fontオブジェクトからフォントを作成して保存する機能もあります。

## 目的・背景

- ブラウザーまたはNode.jsからフォント内の文字形状にアクセスし、描画やフォント編集に利用するためのライブラリです。

## 依存関係

- WOFF2は本体で直接扱わず、事前に解凍してから読み込む方法がREADMEに記載されています。例ではwawoff2を使っています。

## 実行条件

- ブラウザーとNode.jsで動作します。npmまたはCDNから利用できます。WOFF2を扱う場合は、別途解凍が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmの場合は `npm install opentype.js` で導入します。フォントファイルをArrayBufferとして読み込み、`opentype.parse(await buffer)` でFontオブジェクトを取得します。

## 変更履歴

- 2026-12-04: 初回登録
