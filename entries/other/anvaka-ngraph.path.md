---
name: "ngraph.path"
genre: "other"
url: "https://github.com/anvaka/ngraph.path"
repo: "anvaka/ngraph.path"
license: "MIT"
stars: 3148
language: "JavaScript"
created: "2017-09-10"
updated: "2026-07-27"
forks: 196
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3457
archived: false
flags: ["unverified"]
risk_notes: "道路ネットワークデータの提供や、地図アプリ向けの道路経路検索としての動作はREADMEで確認できない。README記載の性能値は作者による測定報告で、独立実測ではない。実行環境の詳細はREADMEの提示範囲で確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139038650541211683"]
fetched_at: "2027-01-01T19:21:14.541635+00:00"
---

# ngraph.path

## 出来ること

- 任意のグラフ上で2ノード間の経路を検索する。READMEにはA*、双方向探索のNBA*、高速だが最短経路を保証しないA* greedyの説明がある。重み付きリンク、有向グラフ、通行不可リンクの指定にも対応する例が掲載されている。道路ネットワークを使うにはグラフデータを別途用意する必要がある。

## 目的・背景

- 経路探索を任意のグラフに適用するライブラリ。READMEでは、ヒープベースの優先度キューと探索状態の再利用を性能上の工夫として説明している。

## 依存関係

- READMEの基本例と重み付きグラフ例ではngraph.graphを使用している。

## 実行条件

- READMEにはnpmからの導入方法と、CDNのUMD版をscriptタグで読み込む方法がある。具体的なNode.js等の対応バージョンは提示されたREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i ngraph.path` で導入する。2. `require('ngraph.path')` で読み込み、グラフを用意する。3. `path.aStar(graph)` で探索器を作り、`find(fromNodeId, toNodeId)` を呼び出す。重み付き経路では `distance`、探索方向の誘導では `heuristic`、通行不可リンクの除外では `blocked` を設定する。

## 変更履歴

- 2027-01-01: 初回登録
