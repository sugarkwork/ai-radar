---
name: "kepler.gl"
genre: "other"
url: "https://github.com/keplergl/kepler.gl"
repo: "keplergl/kepler.gl"
stars: 12169
forks: 1971
open_issues: 222
size_kb: 90979
language: "TypeScript"
created: "2018-02-28"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135925427957088533"]
fetched_at: "2026-12-25T02:39:24.628670+00:00"
---

# kepler.gl

## 出来ること

- 地理座標データを地図上で探索し、空間集計を行う。READMEではCSVやGeoJSONから対話型HTML地図を作る方法と、kepler.gl Liveで編集可能なブラウザーセッションを開く方法を紹介している。Reactコンポーネントとしても利用できる。

## 目的・背景

- 大規模な位置情報データの可視化を目的とするWebアプリケーション。READMEによるとMapLibre GLとdeck.glを基盤とし、数百万点の描画と動的な空間集計に対応する。

## 依存関係

- Reactへの組み込みではReduxを使用する。標準のベースマップにはMapLibre GLを使う。Mapboxのホストするスタイルだけを使用する場合はmapbox-glを導入する。

## 実行条件

- 既存アプリの依存として使う場合はNode 20以降のサポート対象LTSを使用する。リポジトリ開発にはNode 24.21.0を指定している。この環境ではglのソースコンパイルが必要になるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactアプリで `npm install --save @kepler.gl/components maplibre-gl` を実行し、エントリーポイントで `maplibre-gl/dist/maplibre-gl.css` を読み込む。Reduxストアにkepler.glのreducerとtaskMiddlewareを組み込み、`@kepler.gl/components` のKeplerGlを描画する。reducerを別の位置に配置した場合はgetStateで状態へのパスを指定する。

## 変更履歴

- 2026-12-25: 初回登録
