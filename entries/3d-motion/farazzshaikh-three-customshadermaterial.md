---
name: "Custom Shader Material"
genre: "3d-motion"
url: "https://github.com/FarazzShaikh/THREE-CustomShaderMaterial"
license: "MIT"
language: "TypeScript"
repo: "FarazzShaikh/THREE-CustomShaderMaterial"
stars: 1381
forks: 81
open_issues: 1
size_kb: 280119
created: "2020-08-17"
updated: "2025-10-12"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Y0urDumble/status/2135411920500908152"]
fetched_at: "2026-12-23T06:24:46.647345+00:00"
---

# Custom Shader Material

## 出来ること

- 公式READMEによると、Three.jsの標準マテリアルを独自の頂点・フラグメントシェーダーで拡張でき、Vanilla JavaScriptとReactに対応する。出力変数csm_DiffuseColorを使うとベースマテリアルのシェーディングが適用される。csm_FragColorを使うとベースマテリアルによるシェーディングは上書きされる。

## 目的・背景

- Three.jsの標準マテリアルの機能を保ちながら、独自シェーダー出力を利用するためのライブラリとしてREADMEに説明されている。

## 依存関係

- READMEの使用例はThree.jsのマテリアルと、React例ではReact Three FiberのuseRef/useFrame等を利用する。完全な依存関係一覧や対応バージョンは、添付READMEの範囲では確認できない。

## 実行条件

- READMEにはVanillaとReactの使用例がある。Three.jsのバージョン要件、対応ブラウザーやOS、追加の実行条件は添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npm install three-custom-shader-material` または `yarn add three-custom-shader-material` で導入し、Vanillaでは `three-custom-shader-material/vanilla` から、Reactでは `three-custom-shader-material` から読み込む。`baseMaterial`、`vertexShader`、`fragmentShader`、必要に応じて`uniforms`を指定して使用する。

## 変更履歴

- 2026-12-23: 初回登録
