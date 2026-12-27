---
name: "TerriaJS"
genre: "other"
url: "https://github.com/TerriaJS/terriajs"
repo: "TerriaJS/terriajs"
license: "Apache-2.0"
stars: 1425
language: "TypeScript"
created: "2014-02-25"
updated: "2026-12-27"
forks: 407
open_issues: 886
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 124384
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125122250324246894"]
fetched_at: "2026-12-27T23:32:16.596138+00:00"
---

# TerriaJS

## 出来ること

- ブラウザーで地理空間データの閲覧アプリを構築するTypeScript/JavaScriptライブラリ。Cesiumによる3D地球儀表示と、Cesiumを実行できない環境でのLeafletによる2D表示に対応。GeoJSON、KML、CSV、GPX、CZML、シェープファイルなどのローカルファイルや、WMS・WFS・WMTSなどのサービスを扱える。デスクトップからファイルをドラッグ＆ドロップして表示でき、READMEによるとサーバーへのアップロードは不要。時間情報のあるレイヤーのアニメーションや、Web上のデータを含む現在の地図表示を共有するURLの生成にも対応する。

## 目的・背景

- 多様な地理空間データレイヤーを組み合わせて表示する、Webベースの地理空間データ探索アプリを構築するためのライブラリ。READMEではTerriaMapをサイト構築の出発点として案内している。

## 依存関係

- 依存関係はNPMで管理し、Webpackで組み立てる。3D表示にはCesium、2D表示にはLeafletを使用する。

## 実行条件

- Node.js v22以降をサポート。最近のMicrosoft Edge、Mozilla Firefox、Google Chromeに対応するとREADMEに記載。ブラウザー上で動作し、静的Webサイトとして配置することも可能。認証が必要なサービスやCORSに対応しないサービスには、別コンポーネントのTerriaJS Serverまたは代替プロキシURLを利用できる。

対応言語: インターフェースの翻訳としてフランス語、イタリア語、日本語が利用可能。ほかの言語には部分的な翻訳もあるとREADMEに記載。（出典: https://github.com/TerriaJS/terriajs）
日本語対応: インターフェースの日本語翻訳あり。データ内容や検索など、インターフェース以外の日本語対応範囲はREADMEでは明記されていない。（出典: https://github.com/TerriaJS/terriajs）

## 最短手順

- READMEはTerriaMapを使った開始を案内し、詳細な手順として公式のGetting Startedドキュメントを参照している。README記載の案内先: https://docs.terria.io/guide/getting-started/

## 変更履歴

- 2026-12-27: 初回登録
