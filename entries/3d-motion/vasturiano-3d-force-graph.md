---
name: "3D Force-Directed Graph"
genre: "3d-motion"
url: "https://github.com/vasturiano/3d-force-graph"
repo: "vasturiano/3d-force-graph"
license: "MIT"
stars: 6702
language: "HTML"
created: "2017-02-27"
updated: "2026-12-22"
forks: 1048
open_issues: 249
commits_30d: 21
commit_cadence: "daily"
commits_90d: 26
size_kb: 3088
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135370018967683307"]
fetched_at: "2026-12-22T23:19:32.378594+00:00"
---

# 3D Force-Directed Graph

## 出来ること

- 力学ベースのレイアウトでグラフ構造を3次元空間に表示するWebコンポーネント。READMEには方向付きリンク、画像・HTML・テキストのノード、ノード選択、動的なデータ変更、DAG表示などの例が列挙されている。投稿者は量的分析ダッシュボード向けの可視化ツールとして紹介しているが、金融データの取得や分析機能はREADMEから確認できない。

## 目的・背景

- 3次元グラフ可視化をWebアプリケーションに組み込むためのライブラリ。投稿ではGrokBotを使う量的分析ダッシュボード構築に役立つオープンソースツール群の一つとして挙げられている。

## 依存関係

- READMEによると3D描画にThree.js/WebGLを使用し、物理エンジンはd3-force-3dまたはngraphを使用する。

## 実行条件

- WebコンポーネントとしてDOM要素に初期化して使う。READMEにはimport文とCDNのscriptタグによる読み込み例がある。個別のブラウザ対応範囲や必要な実行環境のバージョンは、提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、`import ForceGraph3D from '3d-force-graph';`で読み込む（または`<script src="//cdn.jsdelivr.net/npm/3d-force-graph"></script>`を使う）。続けて`new ForceGraph3D(<myDOMElement>).graphData(<myData>);`の形でDOM要素を指定して初期化し、グラフデータを渡す。

## 変更履歴

- 2026-12-22: 初回登録
