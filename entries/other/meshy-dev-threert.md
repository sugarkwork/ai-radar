---
name: "ThreeRT"
genre: "other"
url: "https://github.com/meshy-dev/ThreeRT"
repo: "meshy-dev/ThreeRT"
license: "MIT"
stars: 1028
language: "TypeScript"
created: "2026-11-10"
updated: "2026-12-27"
forks: 81
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 168170
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2136995897674527093"]
fetched_at: "2026-12-27T11:08:10.302302+00:00"
---

# ThreeRT

## 出来ること

- READMEによると、ThreeRTはThree.jsのシーンをネイティブランタイムで描画するプロジェクトです。READMEは、レイトレーシング対応ハードウェア向けのpath renderer、ネイティブWebGPU上で動くWebGPU renderer、PS3・PS Vita・Nintendo 3DS向けのconsole rendererを説明しています。また、macOS・Windows向けハイブリッドレイトレーシングやAndroid/iOSアプリのビルド例も掲載されています。これらの機能・性能の説明はリポジトリ作者による記述です。

## 目的・背景

- READMEは、Three.jsのシーンやAPIを活用しながら、ブラウザ以外のデスクトップ、モバイル、ゲーム機などでも実行できるランタイムを提供する目的を示しています。描画方式ごとにThree.jsのどの部分を保持し、どこを置き換えるかも説明されています。

## 依存関係

- READMEの例では、Node.js/npmを使うビルド手順が示されています。path rendererはRust/wgpuの計算パストレーサー、WebGPU rendererはwgpuを介したネイティブWebGPUを使用すると説明されています。実行先やrendererによって必要なGPU、SDK、セットアップは異なります。

## 実行条件

- README記載の例では、path rendererはApple silicon搭載MacまたはレイトレーシングGPU搭載Linux、ハイブリッドrendererはmacOSまたはWindows（レイトレーシングGPU推奨）、Android例はUSB接続したAndroid端末と別途記載のAndroid setupを前提にしています。console rendererは各ゲーム機のSDK toolchainでビルドするとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのcoding agent向け例は、リポジトリをcloneして、対象マシンに合うdemoを選んで実行する流れです。path rendererの例は `npm ci && node tools/build.ts --renderer path && path/target/release/threert-path-sample --window`。ハイブリッドrendererの例は `npm ci && npm run build:hybrid && ./out/hybrid/threert-hybrid`。Android例はAndroid setupの後、`npm ci && npm install --global ./cli && threert init hello && cd hello && threert dev android` です。具体的なコマンドと対応環境はREADME記載の範囲です。

## 変更履歴

- 2026-12-27: 初回登録
