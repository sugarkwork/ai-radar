---
name: "Cozywater"
genre: "3d-motion"
url: "https://github.com/LeanEntropy/cozywater"
repo: "LeanEntropy/cozywater"
license: "MIT"
stars: 23
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-21"
forks: 3
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 16478
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136567668123549968"]
fetched_at: "2026-12-26T04:23:36.939661+00:00"
---

# Cozywater

## 出来ること

- three.js向けの水面表現ライブラリ。READMEでは、pond・lake・river・seaのプリセット、浅瀬で減速して砕ける波、浜への薄い遡上と引き波、泡、濡れた砂、深さに応じた色、手続き生成の湖底・川底、平面反射、風による波やさざ波、航跡、浮力、川の流れの問い合わせを機能として説明している。WebGL2とWebGPUに対応すると記載。これらはREADME上の説明で、独立した実測結果ではない。

## 目的・背景

- 作者Ohad Barzilay（Civax）がCozyRaftゲーム開発の一部として開発したとREADMEに記載。three.jsで、やわらかな見た目の水面と水辺の動きを扱うためのライブラリ。

## 依存関係

- READMEによるとpeer dependencyはthree.jsのみ。three.js r187以降、r200未満が必要。

## 実行条件

- TypeScript宣言付きES modules。READMEではWebGL2とWebGPUを案内し、WebGPU利用にはnative WebGPU adapterが必要としている。npm公開前のpreview 0.1.0として、現時点ではリポジトリからビルドする手順を掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start例では、`Water`を読み込み、renderer・scene・cameraとbounds、presetを渡して生成し、`await water.ready`の後にアニメーションループ内で`water.update(dt)`と描画を呼ぶ。導入例は`npm ci`、`npm run build`、`npm run dev`。

## 変更履歴

- 2026-12-26: 初回登録
