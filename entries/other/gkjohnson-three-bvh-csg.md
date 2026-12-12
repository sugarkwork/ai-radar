---
name: "three-bvh-csg"
genre: "other"
url: "https://github.com/gkjohnson/three-bvh-csg"
repo: "gkjohnson/three-bvh-csg"
license: "MIT"
stars: 971
language: "JavaScript"
created: "2022-05-18"
updated: "2026-11-24"
forks: 91
open_issues: 50
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 14
size_kb: 1327
archived: false
flags: ["unverified"]
risk_notes: "READMEは本ライブラリをexperimental, in progressとし、数値精度や例外ケースにより出力形状が完全なtwo-manifoldにならない場合があると記載しています。入力Brushの形状にはtwo-manifold（水密で三角形の貫通がないこと）が必要です。性能・品質の独立検証は未確認です。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:43:56.359520+00:00"
---

# three-bvh-csg

## 出来ること

- three.js上でConstructive Solid Geometry（CSG）演算を行うライブラリです。加算、減算、逆減算、差分、交差、および非ソリッドのHOLLOW演算を提供します。READMEは複雑なケースで他のBSPベースthree.js CSGライブラリより100倍以上高速と主張していますが、独立した性能測定は確認していません。

## 目的・背景

- READMEでは柔軟でメモリ効率がよく、高速かつ動的なCSG実装として説明されています。実験中・開発途上で、三角形分割の不具合や欠落、ポリゴン分割・三角形化などがロードマップに挙げられています。

## 依存関係

- READMEの利用例ではthree-bvh-csgとthreeからクラスやジオメトリをimportしています。READMEはthree-mesh-bvh上の実装と説明しています。依存パッケージのバージョン指定は添付READMEから確認できません。

## 実行条件

- READMEの利用例はJavaScriptのES module形式です。入力するBrushのジオメトリはtwo-manifold（水密で三角形の相互貫通がない形状）である必要があります。READMEには対応するthree.jsのバージョンや実行環境の指定はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、three-bvh-csgからSUBTRACTION、Brush、Evaluatorを、threeからMeshStandardMaterial、Mesh、SphereGeometry、BoxGeometryをimportします。球と箱のジオメトリでBrushを作り、必要に応じて箱のposition.yを設定して両BrushのupdateMatrixWorld()を呼びます。Evaluatorを作成し、evaluator.evaluate(brush1, brush2, SUBTRACTION)で結果を得ます。

## 変更履歴

- 2026-12-12: 初回登録
