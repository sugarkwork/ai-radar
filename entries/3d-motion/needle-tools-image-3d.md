---
name: "Needle Image 3D"
genre: "3d-motion"
url: "https://github.com/needle-tools/image-3d"
repo: "needle-tools/image-3d"
license: "MIT"
stars: 32
language: "JavaScript"
created: "2026-11-10"
updated: "2026-11-30"
forks: 2
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 50
size_kb: 411121
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2134906433196204180"]
fetched_at: "2026-12-21T21:54:13.646139+00:00"
---

# Needle Image 3D

## 出来ること

- 通常のHTML画像要素とJavaScriptファイルで、Image 3Dキャプチャをインタラクティブに表示する。画像をドラッグして回転でき、JavaScriptが無効でも通常の画像として表示される。

## 目的・背景

- Webサイト上で、通常の画像として表示できるWebPに含まれた3Dキャプチャを操作可能にする。

## 依存関係

- READMEによるとブラウザー実行時の依存関係はなく、WebGPUまたはWebGL 2を使用する。

## 実行条件

- ブラウザーで利用する。READMEには、Image 3D用にパッケージされたWebP、または.i3dキャプチャを使う手順がある。通常の画像リサイズや再エンコードで埋め込み3Dデータが失われる場合があるため、パッケージ済みファイルを変更せず配信する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サイトに`img-3d.js`とキャプチャファイルを配置し、HTMLに`<script type="module" src="./img-3d.js"></script>`と`<img data-img-3d src="./model.webp" alt="Product">`を追加する。キャプチャの作成はNeedle Cloudで3DアセットをアップロードしてImage3D variantを生成する方法がREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
