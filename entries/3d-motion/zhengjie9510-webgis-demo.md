---
name: "WebGIS Demo"
genre: "3d-motion"
url: "https://github.com/zhengjie9510/webgis-demo"
repo: "zhengjie9510/webgis-demo"
license: "unknown"
stars: 389
language: "Vue"
created: "2020-05-10"
updated: "2026-11-13"
forks: 91
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 276193
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンスの記載がなく、API上のライセンス情報も不明。掲載されたサンプル素材・データの利用条件も確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125250591366447349"]
fetched_at: "2026-12-28T03:45:12.319640+00:00"
---

# WebGIS Demo

## 出来ること

- READMEによると、CesiumJSの3D Tiles・GeoJSON・Primitive・I3S・天空盒・環境マッピング、点・線・円・多角形の描画、高亮表示や情報ウィンドウ、レーダー走査・移動線・動的壁・水面・雨雪霧などの例を収録。Three.jsの地球表現、PBR材質、法線マップ、花火、軌跡アニメーションも掲載。ケース分類とキーワード検索に対応。

## 目的・背景

- READMEは、学習、実装案の検証、実装方法の参照に使えるWebGIS三次元可視化ケース集として説明している。

## 依存関係

- README記載の技術スタックはVue 3.2.13、CesiumJS 1.147.0、Three.js 0.137.0、Element Plus 2.2.17、Turf.js 6.5.0。

## 実行条件

- README記載のローカル実行手順は、依存関係を`npm install`で導入し、`npm run serve`で開発サーバーを起動する。`npm run build`で本番ビルドを生成し、出力先は`dist/`。READMEは一部のケースに大きなモデル・テクスチャ・動的リソースがあり、初回表示に時間がかかる場合があると述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してプロジェクトディレクトリで`npm install`、続けて`npm run serve`を実行する。公開デモはREADME記載のGitHub Pagesリンクから閲覧できる。

## 変更履歴

- 2026-12-28: 初回登録
