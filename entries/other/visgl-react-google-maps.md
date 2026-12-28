---
name: "@vis.gl/react-google-maps"
genre: "other"
url: "https://github.com/visgl/react-google-maps"
repo: "visgl/react-google-maps"
license: "MIT"
stars: 1968
language: "TypeScript"
created: "2022-11-23"
updated: "2026-12-25"
forks: 195
open_issues: 67
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 45
size_kb: 18922
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125152457315746259"]
fetched_at: "2026-12-28T00:27:39.738403+00:00"
---

# @vis.gl/react-google-maps

## 出来ること

- Google Maps JavaScript API を React アプリに組み込む TypeScript/JavaScript ライブラリ。Map、Marker、AdvancedMarker、InfoWindow、Circle、Polyline、Polygon、Map3D などのコンポーネントを提供する。useMapsLibrary() フックで geocoding、routing、Places、Street View などの追加ライブラリを動的に読み込める。

## 目的・背景

- Maps JavaScript API を React のコンポーネントやフックから利用するためのライブラリ。APIProvider が API を読み込み、配下のコンポーネントに利用コンテキストを提供する。

## 依存関係

- npm パッケージ @vis.gl/react-google-maps と Google Maps JavaScript API を使用する。APIProvider に Google Maps API キーを渡す。

## 実行条件

- TypeScript/JavaScript の React アプリで利用する。README には特定の React、Node.js、OS のバージョン要件は記載されていない。Google Maps API キーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install @vis.gl/react-google-maps を実行し、APIProvider で Map などのコンポーネントを囲む。APIProvider に apiKey、Map に defaultCenter、defaultZoom、mapId などを指定し、子要素として AdvancedMarker などを配置する。

## 変更履歴

- 2026-12-28: 初回登録
