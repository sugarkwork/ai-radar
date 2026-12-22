---
name: "Gaussian-Splat-Lite"
genre: "3d-motion"
url: "https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite"
repo: "WilliamLiu-1997/Gaussian-Splat-Lite"
license: "Apache-2.0"
stars: 1010
language: "JavaScript"
created: "2026-08-03"
updated: "2026-12-21"
forks: 110
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 214883
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134999599182201146"]
fetched_at: "2026-12-21T21:42:12.702824+00:00"
---

# Gaussian-Splat-Lite

## 出来ること

- Three.js向けの3D Gaussian Splattingレンダラー。READMEはWebGPU/WebGL2での描画、PLY・SPZ・SOG・RAD形式の読み込み、RAD・SOG・LCC2のストリーミングLODを説明しています。ほかに深度ぼけ、GPU picking、オフスクリーンキャプチャ、SDF編集、シェーダー修飾子などを機能として挙げています。性能上の優位性はREADMEの「High performance」という説明で、独立した性能測定は確認していません。

## 目的・背景

- Three.jsのシーンで3D Gaussian Splattingを描画し、大きなシーンではカメラ移動に応じて詳細データを読み込むためのライブラリです。これはREADMEの説明に基づく用途です。

## 依存関係

- README記載の導入コマンドは `npm install gaussian-splat-lite three` です。Three.js r188以降（`three >=0.188.0`）が必要です。

## 実行条件

- READMEはWebGPUおよびWebGL2の利用を案内し、WebGPUが使えない場合はWebGPURendererがWebGL2へフォールバックすると説明しています。Three.js r188以降が必要です。対応ブラウザーやGPUの詳細な要件は、提示されたREADME範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順: `npm install gaussian-splat-lite three` で導入します。Three.jsから `WebGPURenderer`、`GaussianSplatRenderer`、`SplatMesh` を読み込み、レンダラーを作って `await renderer.init()` を実行します。Three.jsの `Scene` とカメラを用意し、`new GaussianSplatRenderer({ renderer })` をシーンへ追加します。`new SplatMesh({ url: "/assets/scene.spz" })` を作ってシーンへ追加し、`await splat.initialized` の後に `renderer.setAnimationLoop(() => renderer.render(scene, camera))` で描画します。これはREADMEの手順を転記したもので、実行確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録
