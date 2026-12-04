---
name: "Blockout 2 Real"
genre: "coding-agent"
url: "https://github.com/gokayfem/blockout-to-real"
repo: "gokayfem/blockout-to-real"
license: "MIT"
stars: 29
language: "Python"
created: "2026-11-11"
updated: "2026-11-11"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 908
archived: false
flags: ["unverified"]
risk_notes: "画像生成・分解にはfal APIキーが必要。READMEの品質指標や別シーンでの実行結果は作者の報告で、独立検証は未確認。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120512426047373694"]
fetched_at: "2026-12-03T09:22:02.140146+00:00"
---

# Blockout 2 Real

## 出来ること

- 既存の.blend、glTF/GLB、OBJ、FBX、USD、PLY、STL、プリミティブのJSONシーン仕様、またはアイデアからシーンを用意し、対象ビューの画像を目標にして各オブジェクトのUVテクスチャ、Principled BSDFマテリアル、照明を設定する手順を提供する。出力は編集・再照明・別カメラからのレンダリングが可能な.blendと説明されている。

## 目的・背景

- 作者は、画像だけを生成してシーン編集に使えない問題や、シーンの配置・陰影・マテリアルが目標画像と食い違う問題に対処する方法として説明している。LPIPSなどで比較し、レビュー結果を形状編集に反映する設計もREADMEに記載されている。効果や品質指標はREADME記載の作者報告である。

## 依存関係

- README記載の依存はPython 3.10以上、numpy、scipy、scikit-image、Pillow、opencv-python-headless、torch、torchvision、lpips、fal-client、plyfile、trimesh、および形状・レンダー・マテリアル工程用のBlender 5.2以上。targetとdecomposeにはFAL_KEYに設定したfal APIキーが必要。Marigold-IIDによる任意のroughness処理にはrequirements.txtのオプション依存ブロックを有効にする。

## 実行条件

- BlenderはBLENDER環境変数、PATH上のblender、またはmacOSアプリから利用する。READMEはオフライン経路をサポートしないと記載。doctorでPythonパッケージ、Blender、FAL_KEYを確認できる。ガラス・鏡、プリミティブで作った葉、アニメーション、複数カメラは対象外とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`python3 skills/blockout-to-real/scripts/b2r.py new cases/attic --input attic.blend --look "sunlit attic study, oak beams, late afternoon"`でケースを作り、`python3 skills/blockout-to-real/scripts/b2r.py run cases/attic --iter 0`で1反復を実行する。

## 変更履歴

- 2026-12-04: 初回登録
