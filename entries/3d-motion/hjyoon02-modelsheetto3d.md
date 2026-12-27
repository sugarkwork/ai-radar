---
name: "ModelSheetTo3D"
genre: "3d-motion"
url: "https://github.com/hjyoon02/ModelSheetTo3D"
repo: "hjyoon02/ModelSheetTo3D"
license: "unknown"
stars: 10
language: "Python"
created: "2026-04-30"
updated: "2026-05-02"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12907
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行確認環境はPyTorch 2.6.0/CUDA 12.6のDocker、Blender 4.3.2、NVIDIA RTX 4090。GPUなど他環境での実用性・再現性は未確認。リポジトリのライセンスはGitHub API上でunknown。入力画像のライセンスにより、元画像は配布せずURLと前処理コードを提供するとREADMEに記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137171650403840157"]
fetched_at: "2026-12-27T16:03:47.671937+00:00"
---

# ModelSheetTo3D

## 出来ること

- 手描きのキャラクター設定画（複数視点）を入力として、テクスチャ付きベースメッシュを初期形状に使い、形状を調整して色付きメッシュ、デカール用点群、各視点のレンダリング画像を生成する手順を提供する。READMEではベースメッシュ生成にTRELLISを使用し、他の生成ツールの利用例としてTRELLIS.2とMeshyも挙げている。

## 目的・背景

- 手描き設定画の各視点で耳・靴・髪などの形状が一致しない場合にも、複数視点の情報を使ってキャラクターを再構成する研究の公式実装。READMEはEurographics 2026論文を掲載している。

## 依存関係

- READMEの導入手順は、サブモジュール付きでリポジトリをcloneし、environment.ymlからconda環境を作成するもの。ベースメッシュ生成にはTRELLIS、線画生成にはInformative Drawingsの公式セットアップを参照する。謝辞にはnvdiffrastとAs-Plausible-As-Possibleが記載されている。

## 実行条件

- README記載のテスト環境はDockerイメージ pytorch/pytorch:2.6.0-cuda12.6-cudnn9-devel、Blender 4.3.2、NVIDIA GeForce RTX 4090。入力設定画のセグメント画像、各ビューのyaw角を記したview.txt、正面画像上のデカールマスクを用意し、python src/run_all.py --num {data_num} --blender_exe {blender_path} を実行する。出力はresult/ModelSheets/{data_num}/以下に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recurse-submodules https://github.com/hjyoon02/ModelSheetTo3D.git` を実行し、READMEの手順でconda環境を作成・有効化する。2. 設定画を用意し、`src/preprocess_modelsheet.py`で分割画像を作成する。必要なら画像を編集し、連番ファイルにする。3. データルートに各視点のyaw角を記載した`view.txt`を置き、`src/stages/face_annotation.py`で正面画像のデカールマスクを作る。4. TRELLISとInformative Drawingsをそれぞれの公式手順でセットアップし、README記載のスクリプトでベースメッシュと線画を生成する。5. `python src/run_all.py --num {data_num} --blender_exe {blender_path}`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
