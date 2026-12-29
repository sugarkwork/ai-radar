---
name: "Mapgen4"
genre: "other"
url: "https://github.com/redblobgames/mapgen4"
repo: "redblobgames/mapgen4"
stars: 997
forks: 154
open_issues: 4
size_kb: 455
language: "TypeScript"
created: "2018-12-25"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125786369322524793"]
fetched_at: "2026-12-29T22:53:40.384584+00:00"
---

# Mapgen4

## 出来ること

- 地形を描きながら荒野の地図を再生成することを目指したプロシージャル地図生成器。作者は、リアルな地形より見栄えを優先する設計と説明している。降雨、バイオーム、蒸発、風、斜投影による描画についても背景資料へのリンクがある。

## 目的・背景

- 作者が2017〜2018年に制作し、2023年に更新したプロジェクト。DelaunayとVoronoiのメッシュ、標高用の距離場、マルチスレッド処理などの設計資料がREADMEから参照できる。作者によると、基盤コードは100万超のVoronoiセルを扱える一方、描画などの設定は約2万5千セルで見栄えがよくなるよう設計されている。実用性・再現性は未検証。

## 依存関係

- READMEのビルド手順ではnpmまたはpnpmとesbuildを使用する。地図生成にはDelaunator、fast-2d-poisson-disk-sampling、simplex-noise、flatqueue、描画にはgl-matrixを使用する。

## 実行条件

- READMEはPython 3のHTTPサーバーを起動し、ブラウザーで開く手順を案内している。対応OSやブラウザーの具体的なバージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、そのディレクトリでREADME記載の `npm install -g esbuild`、`npm install`、`./build.sh` を順に実行する。続けて `python3 -m http.server 8000` でサーバーを起動し、ブラウザーで開く。動作は未検証。

## 変更履歴

- 2026-12-29: 初回登録
