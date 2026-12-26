---
name: "three-drape"
genre: "3d-motion"
url: "https://github.com/serdarozturk/three-drape"
repo: "serdarozturk/three-drape"
license: "Apache-2.0"
stars: 28
language: "TypeScript"
created: "2026-12-06"
updated: "2026-12-12"
forks: 5
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 5257
archived: false
flags: ["unverified"]
risk_notes: "READMEには cloth elasticity、pins、wind、球・平面・三角形メッシュ衝突、cloth-cloth contact が動作すると記載されていますが、これは作者の説明であり独立した実測ではありません。ステッチ済み衣服は未移植とされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132672002167095696"]
fetched_at: "2026-12-26T11:39:01.262087+00:00"
---

# three-drape

## 出来ること

- Three.js の Mesh を布としてシミュレーションし、頂点のピン留め、剛性・風・摩擦などのパラメータ設定、球・平面・三角形メッシュとの衝突を扱えます。スキンメッシュやモーフターゲットを適用したアニメーションメッシュも衝突体にできます。cloth-cloth contact にも対応するとREADMEに記載されています。

## 目的・背景

- Neural Deformable Optimizer（NeDO）の推論経路をWGSL compute shaderへ移植し、アニメーションするThree.jsキャラクターに布を着せる用途を目指す独立プロジェクトです。READMEは参照実装をPyTorch・Warp・TritonによるCUDA専用と説明し、本プロジェクトはWebGPU環境で利用するための移植と独自の衝突処理等を加えたものとしています。NeDO作者との提携・承認はないと明記されています。

## 依存関係

- READMEに掲載の実行例は `three-drape`、Three.js、重みファイル（例: `/nedo-48.bin`）を使用します。READMEは重みファイルの入手先や配布条件をこの抜粋内で示していません。

## 実行条件

- READMEではWebGPUを使う構成と、`backend: 'auto'` がWebGPUからCPU solverへフォールバックする設定を説明しています。デモは `npm install` と `npm run dev` で起動し、`npm run build` で相対パスの `dist/` を生成します。`npm test` はNode上のCPUチェックを実行すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `Drape.create({ weights: '/nedo-48.bin' })` で初期化し、`addCloth(mesh, { pin: ... })` で布を登録します。必要に応じて `addSphere`、`addPlane`、`addMesh` で衝突体を追加し、アニメーションループ内から `drape.step(1 / 60)` を呼びます。READMEには、`addMesh` がスキニングやモーフターゲット適用後のメッシュを各stepで読むと記載されています。

## 変更履歴

- 2026-12-26: 初回登録
