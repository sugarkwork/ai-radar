---
name: "h3-js"
genre: "other"
url: "https://github.com/uber/h3-js"
repo: "uber/h3-js"
license: "Apache-2.0"
stars: 1117
language: "JavaScript"
created: "2018-05-08"
updated: "2026-12-30"
forks: 128
open_issues: 13
commits_30d: 24
commit_cadence: "daily"
commits_90d: 41
size_kb: 2309
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139038650541211683"]
fetched_at: "2027-01-01T19:22:12.516944+00:00"
---

# h3-js

## 出来ること

- H3の六角形地理グリッドをJavaScriptから利用できる。READMEには緯度・経度から指定解像度のセルを得る例、セル中心座標と境界の取得、近傍セルの検索、ポリゴン内のセル取得、セル集合からGeoJSON形式のMultiPolygon相当の座標を得る例がある。

## 目的・背景

- H3 Core Libraryのpure-JavaScript版。READMEではNode.js 6以上またはブラウザーで利用でき、C APIと完全な機能互換性を持つと説明している。

## 依存関係

- READMEに記載された導入方法は `npm install h3-js`。コアライブラリはCからEmscriptenでトランスパイルされると説明されている。追加の実行時依存関係はREADME本文から確認できない。

## 実行条件

- Node.js 6以上またはブラウザー。ES6モジュール、CommonJS、ブラウザー向けの事前バンドル済みスクリプトの利用例が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install h3-js` で導入し、ESモジュールなら `import {latLngToCell} from "h3-js";`、CommonJSなら `const h3 = require("h3-js");` として読み込む。例: `h3.latLngToCell(37.3615593, -122.0553238, 7)` で解像度7のセルインデックスを得て、`h3.cellToLatLng(h3Index)` や `h3.cellToBoundary(h3Index)` で中心座標や境界を取得する。

## 変更履歴

- 2027-01-01: 初回登録
