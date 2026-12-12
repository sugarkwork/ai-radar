---
name: "Fabric.js"
genre: "link-asset"
url: "https://github.com/fabricjs/fabric.js"
repo: "fabricjs/fabric.js"
license: "MIT"
stars: 31583
language: "TypeScript"
created: "2010-06-09"
updated: "2026-12-11"
forks: 3655
open_issues: 314
commits_30d: 31
commit_cadence: "daily"
commits_90d: 100
size_kb: 262329
archived: false
flags: []
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:41:58.753538+00:00"
---

# Fabric.js

## 出来ること

- 公式READMEでは、HTML5 canvas向けのJavaScriptライブラリと説明されている。拡大縮小、移動、回転、傾斜、グループ化などの操作、図形、コントロール、アニメーション、画像フィルター、グラデーション、パターン、ブラシを備え、JPG、PNG、JSON、SVGの入出力に対応すると記載されている。

## 目的・背景

- READMEは、Fabric.jsをシンプルで高機能なJavaScript HTML5 canvasライブラリと位置づけている。

## 依存関係

- Node.js向けではcanvas実装にnode-canvas、window実装にjsdomを使用するとREADMEに記載されている。node-canvasの制限や不具合に遭遇する可能性がある。

## 実行条件

- README記載の対応環境はFirefox 58以降、Safari 11以降、Chrome 64以降、ChromiumベースのOperaとEdge、およびNode.js。Node.jsの最低対応バージョンは20。Node.js版ではnode-canvasのセットアップが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー向け新規アプリでは `npm install @fabricjs/browser`、Node.js向けでは `npm install @fabricjs/node` を実行し、それぞれ `import { Canvas } from '@fabricjs/browser'`、`import { StaticCanvas } from '@fabricjs/node'` で読み込む。既存アプリ向けには `npm install fabric` も案内されている。

## 変更履歴

- 2026-12-12: 初回登録
