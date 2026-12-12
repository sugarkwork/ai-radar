---
name: "glslCanvas"
genre: "3d-motion"
url: "https://github.com/patriciogonzalezvivo/glslCanvas"
repo: "patriciogonzalezvivo/glslCanvas"
license: "MIT"
stars: 2297
language: "JavaScript"
created: "2015-07-13"
updated: "2023-07-19"
forks: 206
open_issues: 44
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2494
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:43:34.804460+00:00"
---

# glslCanvas

## 出来ること

- 公式READMEによると、GLSLフラグメントシェーダーと頂点シェーダーをHTML canvasに読み込み、WebGLコンテキストでコンパイルしてアニメーション表示できます。シェーダーはHTML属性で指定する方法とJavaScript APIから読み込む方法があります。

## 目的・背景

- READMEは、シェーダーをHTML canvasへ簡単に読み込むためのJavaScriptライブラリと説明し、作者がBook of ShadersとglslEditorで使用したと述べています。

## 依存関係

- READMEのHTML例ではGlslCanvas.jsをページに読み込みます。npmを使う場合は `npm install glslCanvas` と記載されています。

## 実行条件

- HTML canvasとWebGLを利用します。READMEは、canvas要素に `glslCanvas` クラスを付け、`data-fragment-url` または `data-fragment` 属性でフラグメントシェーダーを指定する方法を示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLに `<canvas class="glslCanvas" data-fragment-url="shader.frag" width="500" height="500"></canvas>` を追加し、README記載の方法でGlslCanvas.jsを読み込みます。シェーダーをHTML内に直接渡す場合は `data-fragment` 属性を使います。

## 変更履歴

- 2026-12-12: 初回登録
