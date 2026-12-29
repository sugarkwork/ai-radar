---
name: "3D-Tiles-RendererJS-3DGS-Plugin"
genre: "3d-motion"
url: "https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin"
repo: "WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin"
license: "Apache-2.0"
stars: 156
language: "TypeScript"
created: "2026-04-17"
updated: "2026-12-21"
forks: 23
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1865262
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2130414620800335993"]
fetched_at: "2026-12-28T23:52:56.777937+00:00"
---

# 3D-Tiles-RendererJS-3DGS-Plugin

## 出来ること

- Three.jsのシーンに3D Gaussian Splattingタイルを読み込み、WebGPUまたはWebGL2で描画するプラグイン。READMEによると、明示・暗黙3D Tiles、glTF/GLB形式の非圧縮・SPZ圧縮タイル、タイル破棄とメモリ計上、大きなGIS/ECEF座標、TilesFadePlugin遷移に対応する。非圧縮タイルはsRGBカラーが必要で、ほかの圧縮形式は非対応。描画用の共有GaussianSplatRendererはアプリ側で作成してシーンに追加する。

## 目的・背景

- 3D Tiles Renderer for Three.jsにGaussian Splattingタイルを組み込み、タイルの読み込みと描画を行うためのプラグイン。READMEでは、GaussianSplatRendererをシーンに追加しない場合、タイルは読み込まれても表示されないと説明している。

## 依存関係

- README記載の要件は、3d-tiles-renderer ^0.5.0、Node.js >=22.12.0（インストール・ビルド時）。プラグイン0.3.1/0.3.2はGaussian Splat Lite ^1.6.0とThree.js >=0.187.0、プラグイン0.3.2はGaussian Splat Lite ^2.0.0とThree.js >=0.188.0の組み合わせを記載。

## 実行条件

- WebAssembly、Web Workers、ES modulesとWebGPUまたはWebGL2を利用できるブラウザーが必要。ネイティブWebGPUには対応ブラウザー/GPUとHTTPSまたはlocalhostの安全なコンテキストが必要。READMEの説明ではWebGPURendererはWebGPUが利用できない場合にWebGL2へフォールバックする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのバージョン表に合わせてプラグイン、Gaussian Splat Lite、Three.js、3d-tiles-rendererをnpmで導入する。
2. Three.jsのWebGPURendererを作成して`await renderer.init()`を実行する（WebGL2を強制する場合は`forceWebGL: true`。WebGLRendererを使う構成も記載）。
3. `TilesRenderer`にタイルセットURLを渡し、カメラと解像度を設定する。
4. `new GaussianSplatRenderer({ renderer })`を作成してシーンに追加し、`TilesFadePlugin`と`GaussianSplatPlugin`をTilesRendererに登録する。
5. 描画ループで`tiles.update()`を呼び、シーンを描画する。終了時はGaussianSplatRendererをThree.js rendererより先に破棄する。

## 変更履歴

- 2026-12-29: 初回登録
