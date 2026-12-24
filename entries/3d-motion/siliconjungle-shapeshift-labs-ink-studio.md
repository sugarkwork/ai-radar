---
name: "@shapeshift-labs/ink-studio"
genre: "3d-motion"
url: "https://github.com/siliconjungle/shapeshift-labs-ink-studio"
repo: "siliconjungle/shapeshift-labs-ink-studio"
stars: 1739
forks: 135
open_issues: 3
size_kb: 38843
language: "JavaScript"
created: "2026-11-16"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/dextune/status/2123348055185572327"]
fetched_at: "2026-12-24T23:13:28.615500+00:00"
---

# @shapeshift-labs/ink-studio

## 出来ること

- JavaScript製ツールキット。signed-distance solidを作成し、pixel-art Gaussian splatへベイクして動かせる。形状・マテリアル・ライティング・アニメーション・キャラクター操作・パーティクル・物理・プロシージャル生成などを含む。JavaScriptまたはJSONでシーンを記述でき、Node/CLIのCPU描画、またはブラウザーのWebGL 2 rendererで描画できる。READMEの説明に基づく機能紹介で、個別の実機検証結果ではない。

## 目的・背景

- 彫刻形状をGaussian splatに変換し、動きや反応を付けたシーンを作成するためのツールキット。ブラウザーで利用する場合、ホストアプリケーション側がエディターUIを用意し、シーンを進行させる。

## 依存関係

- READMEでは宣言済みruntime dependenciesはないとしている。

## 実行条件

- README記載の要件はNode 18以降。ブラウザー描画にはWebGL 2 rendererを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、シーン定義を`model.js`に保存する。`makeBuilder`と`makeSculpt`で形状を作り、`S.bake()`後に`B.finish(...)`でworldを返す。チェックアウトからは`node cli/ink-studio.js render model.js --colored`、インストール後は`npx ink-studio render model.js --colored`で描画する。

## 変更履歴

- 2026-12-24: 初回登録
