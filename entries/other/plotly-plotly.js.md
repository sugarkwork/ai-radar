---
name: "Plotly.js"
genre: "other"
url: "https://github.com/plotly/plotly.js"
repo: "plotly/plotly.js"
license: "MIT"
stars: 18395
language: "JavaScript"
created: "2015-11-05"
updated: "2026-12-01"
forks: 2083
open_issues: 836
commits_30d: 77
commit_cadence: "daily"
commits_90d: 100
size_kb: 2190218
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120446433128243540"]
fetched_at: "2026-12-02T07:18:33.363264+00:00"
---

# Plotly.js

## 出来ること

- 統計チャート、3Dグラフ、科学向けチャート、SVG・タイル地図、金融チャートなど、さまざまなデータ可視化を作成できます。

## 目的・背景

- Plotly.jsは単独で使えるJavaScriptデータ可視化ライブラリで、Plotly.pyおよびPlotly.Rの基盤にもなっています。

## 依存関係

- 数式をプロット内に表示する場合はMathJax v3またはv4を別途読み込む必要があります。

## 実行条件

- READMEにはNode.jsでのimport・require利用と、HTMLのscriptタグでブラウザーから読み込む方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは `npm i --save plotly.js-dist-min` で配布バンドルを導入し、`import Plotly from 'plotly.js-dist-min'` または `require('plotly.js-dist-min')` で読み込みます。ブラウザーではPlotly.jsのscriptを読み込み、`Plotly.newPlot("gd", {"data":[{"y":[1,2,3]}],"layout":{"width":600,"height":400}})` のように描画します。

## 変更履歴

- 2026-12-04: 初回登録
