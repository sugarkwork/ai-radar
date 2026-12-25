---
name: "curtains.js"
genre: "3d-motion"
url: "https://github.com/martinlaxenaire/curtainsjs"
repo: "martinlaxenaire/curtainsjs"
stars: 1840
forks: 114
open_issues: 12
size_kb: 45752
language: "JavaScript"
created: "2018-04-25"
updated: "2025-04-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133462551606305155"]
fetched_at: "2026-12-25T07:12:16.706750+00:00"
---

# curtains.js

## 出来ること

- 画像や動画を含むHTML要素をWebGLのテクスチャ付き平面に変換し、シェーダーで動かせる。CSSで平面のサイズと位置を指定できる。RenderTargetやShaderPassによる後処理、FXAAによるアンチエイリアスのクラスもREADMEに記載されている。

## 目的・背景

- WebGLのメッシュをページ内のDOM要素に合わせて配置する際の手間を減らすために作られた軽量のJavaScriptライブラリ。

## 依存関係

- READMEではHTML・CSS・JavaScriptの基礎、および頂点・フラグメントシェーダー、uniform、GLSL構文の基礎知識を求めている。React向けには別パッケージのreact-curtainsを紹介している。

## 実行条件

- WebGLを利用するブラウザー向け。ES6モジュールを直接読み込む方法、npm経由の導入、dist内のUMDファイルをscriptタグで読み込む方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm i curtainsjs を実行する。2. CurtainsとPlaneをimportする。3. HTMLにcanvas用のコンテナーと画像を含む平面要素を用意し、CSSで配置する。4. 頂点・フラグメントシェーダーをHTMLに定義し、CurtainsとPlaneを初期化する。5. onRenderでtime uniformを更新し、フラグメントシェーダーでテクスチャ座標を変位させる。READMEに各コード例がある。

## 変更履歴

- 2026-12-25: 初回登録
