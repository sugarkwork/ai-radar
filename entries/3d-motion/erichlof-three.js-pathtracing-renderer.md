---
name: "THREE.js-PathTracing-Renderer"
genre: "3d-motion"
url: "https://github.com/erichlof/THREE.js-PathTracing-Renderer"
repo: "erichlof/THREE.js-PathTracing-Renderer"
license: "CC0-1.0"
stars: 2297
language: "GLSL"
created: "2016-07-12"
updated: "2026-11-18"
forks: 204
open_issues: 46
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 134633
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・画質に関する説明は作者の記述であり、独立した実測ではない。リグ付きモデルのボーンアニメーションを読み込んでパストレースする機能はREADMEで調査中とされている。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126232059865952743"]
fetched_at: "2027-01-01T06:07:04.507861+00:00"
---

# THREE.js-PathTracing-Renderer

## 出来ること

- READMEによると、Three.js WebGL上でグローバルイルミネーションとプログレッシブレンダリングを行うパストレーサー。デモではJPG/PNG画像テクスチャ、HDRI環境マップ、GLTFモデルとalbedo・emissive・metallicRoughness・normalマップ、霧などのボリューム表現を扱う。剛体モデルの移動・回転・スケールとBVHのリアルタイム更新も紹介されている。

## 目的・背景

- ブラウザー上でパストレーシングとレイマーチングを使ったレンダリングを試せるデモ群と実装を提供する。READMEは反射・屈折、バウンス照明、ソフトシャドウ、コースティクス等を機能として挙げているが、性能や画質の記述は作者による説明。

## 依存関係

- READMEではThree.jsとWebGLを基盤としている。

## 実行条件

- READMEはデスクトップでマウス操作とWASD/QZ等、モバイルでスワイプ・画面上の矢印・ピンチ操作を案内している。個別デモの動作環境や必要なブラウザー/APIバージョンは添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのライブデモを開き、デスクトップでは画面をクリックしてマウスを捕捉し、マウス移動とWASD/QZで視点を操作する。画像テクスチャはBilliard Table Demo、HDRI環境はHDRI Environment Demo、GLTFモデルはGLTF Model ViewerまたはAnimated BVH Model Demoで確認できる。

## 変更履歴

- 2027-01-01: 初回登録
