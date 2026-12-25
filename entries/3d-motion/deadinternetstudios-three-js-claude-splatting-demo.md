---
name: "Reality Origami"
genre: "3d-motion"
url: "https://github.com/DeadInternetStudios/three-js-claude-splatting-demo"
repo: "DeadInternetStudios/three-js-claude-splatting-demo"
stars: 6
forks: 0
open_issues: 0
size_kb: 2037
language: "HTML"
created: "2026-11-16"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123499050234433644"]
fetched_at: "2026-12-25T05:00:31.988029+00:00"
---

# Reality Origami

## 出来ること

- Three.jsとSparkを使ったブラウザー上の手続き型3D世界。5種類の環境を移動・飛行でき、地形を惑星状に丸める、ねじる、折り返す、波紋を送る操作がある。写真モードと位置共有リンクにも対応する。

## 目的・背景

- 作者はシード、時刻、カメラからGPU上でGaussian splatを生成する方式を説明している。地形変形ではヤコビ行列で共分散を更新し、CPU側の地形計算との照合や描画範囲外の除外を実装している。READMEによると5環境で描画されたsplat数の中央値は983,053。これは作者の測定値。

## 依存関係

- three.js、Spark 2.4。開発サーバーにはViteを使用する。ソースはTypeScriptとGLSLで構成される。

## 実行条件

- WebGL 2と浮動小数点テクスチャへのレンダリングに対応するGPUが必要。描画解像度はlow、medium、high、autoから選択できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで npm ci を実行し、続いて npm run dev を実行する。ブラウザーで開き、WASDとマウスで移動、Fで飛行、1〜4で地形を変形する。単一HTMLが必要なら npm run build:single を実行する。

## 変更履歴

- 2026-12-25: 初回登録
