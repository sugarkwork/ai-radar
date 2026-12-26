---
name: "Ink Walker Street"
genre: "3d-motion"
url: "https://github.com/ChetasLua/ink-walker-street"
repo: "ChetasLua/ink-walker-street"
license: "MIT"
stars: 22
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 125
archived: false
flags: ["unverified"]
risk_notes: "README記載の参照実行（30フレーム、RTX PRO 6000で14.6分）は作者の報告で、独立実測ではありません。READMEに記載されたBlender 5.2、Python 3.13、Cycles OPTIX等の実行条件は、別環境での再現性を確認したものではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133079686733586514"]
fetched_at: "2026-12-26T04:35:16.670467+00:00"
---

# Ink Walker Street

## 出来ること

- コードからBlenderの3Dシーン（街、建物、車両、クリーチャーのポーズ、カメラ）を構築し、Pythonのペイント処理でインク、ブラシ効果、色調整、粒子表現を加える。READMEによると、メッシュとテクスチャ、ペイント画素はコードから生成される。完成動画と.blendは最新リリースに添付と記載されている。

## 目的・背景

- 参照アニメーションの見た目に合わせた30枚の描画によるショット。READMEは、フレームごとの色調整値や効果配置、カメラの押し込み曲線、提示タイミングは参照を見て設定した数値であり、参照動画の画素を生成に使っていないと説明する。参照動画は任意の左右比較動画を作る場合にencode.pyから読み込まれる。

## 依存関係

- README記載: Python 3.13、Blender 5.2のbpy、numpy、opencv-python、scipy、numba、skia-python、OpenEXR、ffmpeg。

## 実行条件

- READMEの参照実行は30フレーム、1956×1424、RTX PRO 6000 1枚で全工程14.6分。render.pyはCyclesのOPTIXを使用し、納品フレームは12 samplesと記載。これらは作者の報告で、独立検証された実行結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのフォルダで、順に `python textures.py` でプロシージャルテクスチャを生成し、`python render.py --frames 1-30 --scale 2.0 --samples 12 --passes env,char --out render` でレンダリング、`python comp.py render frames 1-30` でペイント合成を実行する。必要なら `python encode.py frames video SOURCE.mp4` で動画を作成し、`python make_blend.py ink_walker_street.blend` でアニメーション付きBlenderファイルを再構築する。SOURCE.mp4は左右比較動画用とREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録
