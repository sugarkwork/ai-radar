---
name: "CesiumJS"
genre: "link-asset"
url: "https://github.com/CesiumGS/cesium"
repo: "CesiumGS/cesium"
license: "Apache-2.0"
stars: 16105
language: "JavaScript"
created: "2012-03-02"
updated: "2026-12-21"
forks: 3924
open_issues: 1730
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1311262
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:26:03.813750+00:00"
---

# CesiumJS

## 出来ること

- Webブラウザー上で、プラグインなしに3D地球儀や2D地図を表示するJavaScriptライブラリ。WebGLによるハードウェア加速グラフィックスを使い、動的データの可視化に対応する。Cesium ionまたは他のソースから3D Tilesなどの標準形式データをストリーミングできる。

## 目的・背景

- オープンな形式を基盤とし、大規模データセットとの相互運用とスケーリングを想定して設計されている。

## 依存関係

- npmパッケージを使う場合は、Webpack、Parcel、Rollupなどのモジュールバンドラーを利用する構成が案内されている。個別モジュールのimportにより、多くのビルドツールでtree shakingを利用できる。

## 実行条件

- JavaScript対応のWebブラウザーで実行する。READMEはWebGL、プラグイン不要、クロスプラットフォーム・クロスブラウザー対応と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- モジュールバンドラーを使うアプリでは `npm install cesium --save` を実行し、アプリコードで `import { Viewer } from "cesium";` と `import "cesium/Build/Cesium/Widgets/widgets.css";` を記述して、`new Viewer("cesiumContainer")` でViewerを作成する。

## 変更履歴

- 2026-12-22: 初回登録
