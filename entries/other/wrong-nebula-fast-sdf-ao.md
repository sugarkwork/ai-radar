---
name: "Fast SDF AO & GI"
genre: "other"
url: "https://github.com/wrong-nebula/Fast-SDF-AO"
repo: "wrong-nebula/Fast-SDF-AO"
flags: ["unverified"]
risk_notes: "READMEに記載された性能・画質の数値は作者によるベンチマーク報告で、独立した再測定や再現性は未確認。"
stars: 119
forks: 12
open_issues: 0
size_kb: 8348
language: "HTML"
created: "2026-11-14"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 83
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131932118733222106"]
fetched_at: "2026-12-27T05:56:50.024508+00:00"
---

# Fast SDF AO & GI

## 出来ること

- Three.js向けに、ベイクした符号付き距離場（SDF）を使うリアルタイムAOと多重反射の拡散GIを提供する。READMEではWebGPU ComputeとWebGL2に対応し、ソフトシャドウ、ミラー・粗い光沢反射、移動オブジェクトの影・遮蔽・色付きGI・反射を説明している。OBJ/PLYメッシュからのSDFベイクCLI、WebGL2素材へのAO適用例、Three.js r187以降のWebGPU/TSL例も掲載されている。これらの機能・性能はREADME上の説明であり、独立検証は未確認。

## 目的・背景

- READMEでは、ライトマップやプローブグリッド、ハードウェアレイトレーシングに頼らず、SDFを使ってThree.jsのAO・GI・反射を実行するプロジェクトとして説明されている。READMEによれば、メッシュと点群をSDFへベイクでき、画面外からの色の回り込みにはradiance volumeを使う。

## 依存関係

- READMEによると、ブラウザー向けデモはThree.jsとアドオンを固定CDN URLから読み込む。SDFベイクCLIは初回実行時にC++17でtools/bake_sdf.cppをコンパイルし、外部依存なしと記載されている。

## 実行条件

- READMEに記載されたデモの実行条件は、HTTP経由でディレクトリを配信し、WebGL 2対応ブラウザーでindex.htmlを開くこと。WebGPU版はwebgpu.htmlのデモとして案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `npx bake-sdf --obj scene.obj --lo -6.5 -6.5 -0.5 --span 13 13 6.5 --res-xyz 112 112 56 --clip 1.5 --reach 1.12 --f16 --validate 2000 --out scene.f16` でOBJからSDFを生成する。次にThree.jsで `loadSDF` にSDFファイル、寸法、形式を渡し、`patchMaterialWithSDFAO` にフィールドの範囲と半径を指定して素材へ適用する例がある。

## 変更履歴

- 2026-12-27: 初回登録
