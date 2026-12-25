---
name: "JSXGraph"
genre: "other"
url: "https://github.com/jsxgraph/jsxgraph"
repo: "jsxgraph/jsxgraph"
stars: 1533
forks: 228
open_issues: 64
size_kb: 134601
language: "JavaScript"
created: "2012-06-02"
updated: "2026-12-23"
archived: false
license: "LGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:05:16.164649+00:00"
---

# JSXGraph

## 出来ること

- READMEによると、対話的な幾何図形、関数グラフ、チャート、データ可視化をWebページに埋め込める。SVG、Canvas、VMLを利用し、マルチタッチにも対応する。

## 目的・背景

- 数学の教材や可視化をブラウザで提供するためのJavaScriptライブラリ。バイロイト大学の研究・教育組織で開発されている。

## 依存関係

- ライブラリ自体は他のライブラリに依存しない。ビルド時はNode.jsとnpmを使用し、npm installで必要なツールを導入する。

## 実行条件

- Web利用にはJavaScript対応ブラウザとjsxgraphcore.js、jsxgraph.cssが必要。READMEでは主要ブラウザに対応すると説明している。ビルド手順にはNode.js v0.6+と記載されているが、現行の依存パッケージとの適合性は未確認。ライセンスはREADME上でGNU LGPL v3以降またはMITのデュアルライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHTMLテンプレートにCDNのjsxgraphcore.jsとjsxgraph.cssを読み込むタグを追加する。divにid="jxgbox"とclass="jxgbox"を設定し、寸法を指定する。JXG.JSXGraph.initBoard('jxgbox', {boundingbox: [-8, 8, 8, -8]})でボードを作成し、board.create('point', [1, 3], {name: 'point'})で点を配置する。

## 変更履歴

- 2026-12-25: 初回登録
