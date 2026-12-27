---
name: "LittleJS"
genre: "other"
url: "https://github.com/KilledByAPixel/LittleJS"
repo: "KilledByAPixel/LittleJS"
license: "MIT"
stars: 4451
language: "JavaScript"
created: "2021-09-23"
updated: "2026-12-27"
forks: 249
open_issues: 3
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 45420
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/BeyondTheBoxCN/status/2136982899152805978"]
fetched_at: "2026-12-27T08:00:21.315765+00:00"
---

# LittleJS

## 出来ること

- READMEによると、LittleJSはHTML5ゲームエンジンで、WebGL2とCanvas2Dのハイブリッド描画、2D/3Dレンダリング、物理、パーティクル、音声、入力処理を備える。3Dでは形状生成、OBJ読み込み、glTFのインポートとエクスポート、地形・ボクセル、ライトや反射、カメラ、レベルエディターなどを説明している。これらはREADMEの機能説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- READMEは、シンプルさと性能を重視した軽量なオープンソースHTML5ゲームエンジンとしてLittleJSを紹介している。例の実行と編集ができるブラウザー上のExample Browserも案内している。

## 依存関係

- READMEの手順では、ViteスターターはNode/npmを使い `npm install` と `npm run dev` を実行する。npm利用では `npm install littlejsengine` を案内。単一HTMLの例はエンジンファイルをscriptタグで読み込み、追加読み込みなしで動作すると説明されている。

## 実行条件

- READMEは現代のWebブラウザーとモバイル端末への対応をうたい、TypeScriptとモジュール利用も案内している。単一HTML例はサーバーなしでファイルから実行できるとの説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの単一HTML手順では、GitHubの最新リリースを取得するか `npm install littlejsengine` を実行し、HTMLに `node_modules/littlejsengine/dist/littlejs.js` を読み込むscriptタグを置く。ゲーム初期化・更新・描画用の関数を定義し、`engineInit(...)` で開始する。Viteの場合は `npx degit KilledByAPixel/LittleJS/examples/vite-starter my-game`、`cd my-game`、`npm install`、`npm run dev` の順に実行する。

## 変更履歴

- 2026-12-27: 初回登録
