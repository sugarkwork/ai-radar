---
name: "NVIDIA 3D Object Reconstruction Framework"
genre: "3d-motion"
url: "https://github.com/NVIDIA/3DObjectReconstruction"
repo: "NVIDIA/3DObjectReconstruction"
stars: 259
forks: 25
open_issues: 0
size_kb: 12468
language: "Python"
created: "2025-07-18"
updated: "2026-07-06"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133351468560441489"]
fetched_at: "2026-12-25T08:47:24.476054+00:00"
---

# NVIDIA 3D Object Reconstruction Framework

## 出来ること

- READMEによると、FoundationStereoでステレオ深度を推定し、SAM2で対象物を分割する。姿勢推定と特徴点対応を利用して複数視点を整合させ、Neural SDFで表面を再構成する。テクスチャ付きOBJの出力を説明しており、2026年6月の更新ではUSD/USDZ出力も追加された。OBJはBlenderへの素材取り込みに利用できる形式だが、READMEにはBlender固有の連携手順は示されていない。

## 目的・背景

- 実物を複数視点から撮影し、デジタルツインやシミュレーション用の3D素材に変換するための参照実装。READMEは実環境テストで30分未満の生成を報告しているが、提示範囲では測定条件を確認できない。

## 依存関係

- READMEにFoundationStereo、SAM2、RoMa、姿勢推定、Neural SDFが記載されている。更新版では姿勢最適化にTheseusを使用し、FoundationStereoにはNVIDIA TAO ToolkitのONNX重みを利用できる。Docker ComposeとJupyterまたはCLIを使用する手順が案内されている。各依存物のライセンスや詳細なバージョン制約は添付範囲では確認できない。

## 実行条件

- 同期した左右カメラ画像、既知の内部パラメータとステレオ基線、複数視点の連番画像が必要。READMEは連続視点間の重なり60〜80%を指定する。CUDAによる姿勢推定とGPUによる表面再構成が説明されている。Dockerはx86_64とARM64を自動判別し、Jetson Orinでの試験を報告している。最低GPUメモリやOSの詳細は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象物を左右のカメラで同期撮影する。READMEは対象物の分離、一定の照明、15〜30度刻みの全周撮影を推奨する。2. 画像をdata/left/とdata/right/に対応する連番で配置する。3. data/configs/base.yamlに実測のカメラ内部行列と基線を設定する。4. READMEのDocker Composeによるセットアップに従い、JupyterノートブックまたはCLIから再構成を実行する。5. テクスチャ付きOBJを出力し、必要に応じて下流の3D制作環境で確認する。

## 変更履歴

- 2026-12-25: 初回登録
