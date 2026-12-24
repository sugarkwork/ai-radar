---
name: "Cloud Lab"
genre: "3d-motion"
url: "https://github.com/lovisdotio/cloud-lab"
repo: "lovisdotio/cloud-lab"
license: "MIT"
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-14"
forks: 100
open_issues: 4
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 3556
archived: false
stars: 1000
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2133725180367385046"]
fetched_at: "2026-12-24T22:21:33.186336+00:00"
---

# Cloud Lab

## 出来ること

- WebGL 2で体積雲をリアルタイム描画する。8種類の雲形状と7種類のライティングを組み合わせられ、seed、カメラ、風の位相を保ったまま照明を変更できる。時間、風、shear、lift、swirlを指定して雲の動きを調整できる。断面表示、直接光と合成結果の比較表示にも対応。READMEは複数散乱を減衰項と3Dライティングキャッシュで近似し、流体ソルバーは使わず時間変化する座標場で動かすと説明している。

## 目的・背景

- 体積雲の形状・照明・動きをWebGL 2上で描画し、別のレンダラーではテクスチャとして利用できるようにする。

## 依存関係

- READMEによると、実行時パッケージ依存関係とビルド手順は不要。JavaScriptモジュール、GLSL、ノイズボリュームを同じ配信ディレクトリに置く。

## 実行条件

- WebGL 2対応環境が必要。静的サイトへengineディレクトリをコピーし、HTTP経由で配信する。READMEにはNode.jsのテスト実行例もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- engineディレクトリを静的サイトへコピーし、GLSLとノイズボリュームをJavaScriptモジュールの隣に置いてHTTP配信する。HTMLにcanvasを用意し、`createCloudRenderer(canvas)`で初期化、`scene({ cloud: 'cumulus', lighting: 'gold', seed: 18 })`と`frame(...)`でシーンとカメラを作成する。`requestAnimationFrame`内で`renderer.draw(sky, camera, ms / 1000)`を呼び、終了時に`renderer.dispose()`を呼ぶ。

## 変更履歴

- 2026-12-24: 初回登録
