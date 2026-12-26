---
name: "OpenLayers"
genre: "other"
url: "https://github.com/openlayers/openlayers"
repo: "openlayers/openlayers"
license: "BSD-2-Clause"
stars: 12716
language: "JavaScript"
created: "2012-06-20"
updated: "2026-12-26"
forks: 3244
open_issues: 905
commits_30d: 74
commit_cadence: "daily"
commits_90d: 100
size_kb: 149243
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124450317282496685"]
fetched_at: "2026-12-26T23:40:19.856763+00:00"
---

# OpenLayers

## 出来ること

- Webページ上にインタラクティブな地図を作成し、任意のソースから読み込む地図タイル、ベクターデータ、マーカーを表示できる。必要なコンポーネントだけをアプリケーションに取り込める。

## 目的・背景

- 地理情報の幅広い活用を進める目的で開発された、無料・オープンソースのJavaScriptライブラリ。

## 依存関係

- READMEの導入手順ではnpmで`ol`パッケージをインストールする。Node.jsベースの環境を使わないプロトタイピング例としてSkypackの例も案内されている。

## 実行条件

- READMEでは、世界の利用率が1%を超える現代的なブラウザーで動作すると説明されており、Chrome、Firefox、Safari、Edgeを含む。旧式ブラウザーではポリフィルが必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install ol`でインストールし、`ol/Map`、`ol/View`、`ol/layer/Tile`、`ol/source/XYZ`から必要なものをimportする。READMEの例ではXYZソースにタイルURLを設定し、`Map`のtarget、layers、viewを指定して地図を作成する。

## 変更履歴

- 2026-12-26: 初回登録
