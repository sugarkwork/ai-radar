---
name: "react-map-gl"
genre: "other"
url: "https://github.com/visgl/react-map-gl"
repo: "visgl/react-map-gl"
license: "unknown"
stars: 8540
language: "TypeScript"
created: "2015-10-08"
updated: "2026-12-28"
forks: 1361
open_issues: 108
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 37296
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは提供されたGitHub API情報でunknownです。READMEにはライセンス条件の記載がありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139038650541211683"]
fetched_at: "2027-01-01T19:16:02.334942+00:00"
---

# react-map-gl

## 出来ること

- React APIを通じてmapbox-glまたはmaplibre-glを利用するReactコンポーネントを提供します。READMEの例では地図の初期表示位置、ズーム、表示サイズ、スタイルを指定しています。

## 目的・背景

- Reactアプリに地図レンダラーを組み込むためのコンポーネント集です。READMEはMapboxとMapLibreの利用例を示しています。

## 依存関係

- README記載の要件はReact 16.3以上です。MapLibreを使う場合はreact-map-glとmaplibre-gl、Mapboxを使う場合はreact-map-glとmapbox-glをインストールします。

## 実行条件

- React 16.3以上。地図表示にはMapLibreまたはMapboxのレンダラーとスタイルが必要です。Mapboxの例ではアクセストークンを指定しています。READMEのMapLibre例にもスタイルURLとアクセス用トークンを含む設定例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MapLibreの場合は`npm install react-map-gl maplibre-gl`を実行し、`react-map-gl/maplibre`からMapを読み込み、MapLibre CSSを読み込みます。Mapboxの場合は`npm install react-map-gl mapbox-gl`を実行し、`react-map-gl/mapbox`からMapを読み込んでMapboxアクセストークン、初期位置、ズーム、サイズ、スタイルを設定します。

## 変更履歴

- 2027-01-01: 初回登録
