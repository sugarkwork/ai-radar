---
name: "topojson-client"
genre: "other"
url: "https://github.com/topojson/topojson-client"
repo: "topojson/topojson-client"
license: "ISC"
stars: 245
language: "JavaScript"
created: "2016-10-30"
updated: "2022-08-31"
forks: 61
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 210
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138253770391703894"]
fetched_at: "2027-01-01T00:20:45.082347+00:00"
---

# topojson-client

## 出来ること

- TopoJSONを操作し、GeoJSONへ変換するJavaScriptモジュール。公式READMEには、`feature`によるGeoJSON Feature/FeatureCollectionへの変換、`mesh`による共有境界を一度だけ描画できるメッシュの取得、`merge`による隣接ポリゴンの内部境界を除いた結合、`neighbors`による隣接オブジェクトのインデックス取得が記載されています。

## 目的・背景

- TopoJSONの地物を標準的な描画ツールで扱えるGeoJSONに変換し、共有境界の効率的な描画や地物の結合・隣接判定などを行うためのライブラリです。

## 依存関係

- READMEの利用例ではD3.jsとtopojson-clientを読み込み、`d3.geoPath`でCanvasへ描画しています。NPM利用時の導入方法は `npm install topojson-client` と記載されています。

## 実行条件

- ES2015 modulesを使う互換環境ではnamespace importに対応し、AMD、CommonJS、vanilla環境もサポートするとREADMEに記載されています。vanilla環境では `topojson` グローバルを利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、TopoJSONデータを読み込んで `topojson.mesh(us)` を `d3.geoPath().context(context)` に渡し、Canvasのパスとして描画します。個別の地物をGeoJSONにする場合は `topojson.feature(topology, "foo")` を使います。

## 変更履歴

- 2027-01-01: 初回登録
