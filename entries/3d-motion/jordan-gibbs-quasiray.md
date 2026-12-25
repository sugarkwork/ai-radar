---
name: "QuasiRay"
genre: "3d-motion"
url: "https://github.com/jordan-gibbs/QuasiRay"
repo: "jordan-gibbs/QuasiRay"
stars: 81
forks: 8
open_issues: 1
size_kb: 285045
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 19
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133487372801282199"]
fetched_at: "2026-12-25T05:38:17.689837+00:00"
---

# QuasiRay

## 出来ること

- Three.js向けのリアルタイムWebGPUレンダラー。三角形メッシュからGaussian splatを生成して表面照明をキャッシュする。影・反射・屈折にはレイを使用し、カメラ移動時には照明を再利用しながら反射を更新する。

## 目的・背景

- 可視形状は元の三角形とラスタライズで扱い、近傍のsplatを照明推定に利用する。READMEによれば、学習や事前生成済みsplatファイルは不要。近似の限界については同梱の描画解説を参照。

## 依存関係

- ローカル実行にはNode.js 24とWebGPU対応ブラウザーが必要。SDKの導入先はThree.js r187。シーン、HDR環境、テクスチャはリポジトリに含まれる。コードと文書はMIT、同梱素材は個別ライセンス。

## 実行条件

- SDKとLabはlocalhostまたはHTTPS、および動作するWebGPUアダプターが必要。WebGPUが利用できない場合、照明デモとKitchenは静止画を表示する。動的照明は0.2 alpha SDKのオプション。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをgit cloneし、QuasiRayディレクトリでnpm ci、npm run devを実行する。Viteが表示するURLを開く。既定ポートは5173。SDK利用時はnpm run pack:sdkで.tgzを作成し、Three.js r187とともに導入する。メッシュを読み込んでからQuasiRayRendererを初期化し、アニメーションループでgi.render()を呼ぶ。

## 変更履歴

- 2026-12-25: 初回登録
