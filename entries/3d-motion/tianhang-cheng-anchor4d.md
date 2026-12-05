---
name: "Anchor4D"
genre: "3d-motion"
url: "https://github.com/Tianhang-Cheng/Anchor4D"
repo: "Tianhang-Cheng/Anchor4D"
license: "Apache-2.0"
stars: 33
language: "Python"
created: "2026-10-08"
updated: "2026-12-02"
forks: 2
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 164017
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、コードはApache-2.0だが、重みには別条件がある。重みの利用条件は添付資料から確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CY160909/status/2128978402275156438"]
fetched_at: "2026-12-05T08:33:18.272012+00:00"
---

# Anchor4D

## 出来ること

- 静的な三角形メッシュと動画フレーム列から、入力メッシュのトポロジーを保ったまま各フレームの頂点位置を生成する。出力は頂点位置の時系列で、制御可能な骨格ではない。

## 目的・背景

- 骨格リグを事前に作らずに動画の動きをメッシュへ反映する手法。READMEでは、Wan2.2の動画特徴、カメラ情報、点追跡相関から、測地線を考慮した注意機構を持つモデルでメッシュ系列を生成すると説明している。学習データと学習コードは未公開と記載。

## 依存関係

- README記載の環境作成方法は、environment.yml（Python 3.11、PyTorch 2.7、CUDA 12.8向けwheel）またはPython 3.11のuv環境とrequirements.txt。推論用にAnchor4Dの重みと、Wan2.2-TI2V-5Bの一部ファイルを取得する手順も示されている。

## 実行条件

- READMEによると、120K頂点のメッシュでGPUメモリ約10 GBが必要。推論入力は16枚以上の正方形RGBAフレーム、フレーム0のメッシュ（obj、ply、glb等）とNeRF-synthetic形式の静的カメラパラメータ。動画フレームは透明背景が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) environment.ymlで環境を作成して有効化する。2) Anchor4Dの重みとWan2.2-TI2V-5Bの必要ファイルを取得する。3) フレーム0のメッシュ、透明背景のRGBAフレーム列、カメラJSONを用意する。4) `python scripts/infer.py --mesh mesh.obj --frames frames/ --camera camera.json --out outputs/my_clip` を実行する。出力は頂点位置と面を含むanimation.npz。`--obj`を付けるとフレームごとのOBJも出力する。

## 変更履歴

- 2026-12-05: 初回登録
