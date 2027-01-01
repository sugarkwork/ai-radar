---
name: "Supercluster"
genre: "other"
url: "https://github.com/mapbox/supercluster"
repo: "mapbox/supercluster"
license: "ISC"
stars: 2409
language: "JavaScript"
created: "2015-12-12"
updated: "2026-12-31"
forks: 309
open_issues: 38
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 378
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139038650541211683"]
fetched_at: "2027-01-01T19:16:57.925604+00:00"
---

# Supercluster

## 出来ること

- ブラウザーとNode.jsでGeoJSONのPoint/MultiPointをズームレベルに応じてクラスタ化し、クラスタとポイントをGeoJSON Featureとして取得できる。クラスタの子要素・全ポイント・展開ズームの取得、タイル形式での出力、クラスタ属性の集約にも対応する。READMEはMapbox GL JSのクラスタリングに使われていると説明している。

## 目的・背景

- 地理空間ポイントをブラウザーやNode.jsでクラスタ化するライブラリ。READMEにはLeaflet上で600万点をクラスタ化するデモ画像が掲載されているが、掲載環境や再現条件の説明はREADMEにない。

## 依存関係

- READMEの利用例ではNPMまたはYarnでインストールする。TypeScript宣言はライブラリに同梱される。

## 実行条件

- JavaScriptライブラリとしてブラウザーまたはNode.jsで利用できる。READMEはNodeのバージョンや必要な実行環境の詳細を指定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install supercluster`または`yarn add supercluster`で導入し、`new Supercluster({radius: 40, maxZoom: 16})`で作成する。GeoJSON Feature配列を`load(points)`に渡し、`getClusters([westLng, southLat, eastLng, northLat], zoom)`で範囲と整数ズームに対応するクラスタ・ポイントを取得する。

## 変更履歴

- 2027-01-01: 初回登録
