---
name: "mapview"
genre: "other"
url: "https://github.com/r-spatial/mapview"
repo: "r-spatial/mapview"
stars: 554
forks: 97
open_issues: 103
size_kb: 514235
language: "JavaScript"
created: "2015-08-20"
updated: "2026-10-14"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122562878565720109"]
fetched_at: "2026-12-22T13:56:28.307581+00:00"
---

# mapview

## 出来ること

- 複数の空間オブジェクトを背景地図上に表示し、形状と属性を調べられる。viewExtentで境界範囲、viewRGBでラスターの実色・疑似色を表示できる。mapshotはHTMLやPNGなどへの保存に対応する。描画は既定のleafletに加え、mapdeckも選択できる。

## 目的・背景

- Rで空間データを素早く対話的に可視化し、形状と属性を調べるためのパッケージ。READMEでは発表用の仕上げよりも迅速な探索を主目的としている。

## 依存関係

- READMEではsf、raster、stars、sp、satelliteの空間クラスを対応対象として挙げている。描画にはleafletまたはmapdeckを使用する。開発版の導入例ではremotesを使用する。必須・任意依存の完全な区分はREADMEに記載されていない。

## 実行条件

- R環境を使用する。READMEにはOSやRの最低バージョンの指定はない。ライセンス表示はGPL（>= 3）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rで `install.packages("mapview")` を実行し、導入後に `library(mapview)` を読み込む。READMEの基本例は `mapview(breweries)`。mapdeckを選ぶ場合は `mapviewOptions(platform = "mapdeck")` を設定する。

## 変更履歴

- 2026-12-22: 初回登録
