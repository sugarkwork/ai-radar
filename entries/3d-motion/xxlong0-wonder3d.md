---
name: "Wonder3D"
genre: "3d-motion"
url: "https://github.com/xxlong0/Wonder3D"
repo: "xxlong0/Wonder3D"
stars: 5469
forks: 442
open_issues: 158
size_kb: 106180
language: "Python"
created: "2023-10-14"
updated: "2025-03-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133472277480308933"]
fetched_at: "2026-12-25T05:56:18.398136+00:00"
---

# Wonder3D

## 出来ること

- 単一画像から複数視点の法線マップとカラー画像を生成し、法線融合によってテクスチャ付き3Dメッシュを復元する。法線・カラー画像のみを生成するローカルGradioデモと、復元まで行うデモも用意されている。

## 目的・背景

- CVPR 2024 Highlightとして紹介されている手法。クロスドメイン拡散モデルで視点間と画像種別間の整合性を扱い、表面の向きを表す法線と色情報を復元に利用する。

## 依存関係

- Linuxの準備手順ではConda、requirements.txt、tiny-cuda-nnのPyTorch bindingsを使用する。READMEのパイプライン例はPyTorch、torchvision、Diffusers、Pillow、NumPy、Requestsを使用。Diffusersは0.19.3でのみテストされ、新しい版では競合する可能性があると記載されている。復元手順ではSAMのチェックポイントを配置し、背景除去にはClipdropまたはrembgを利用できる。

## 実行条件

- READMEにはLinuxのセットアップ手順があり、Windowsはmain-windowsブランチ、Dockerはdocker/README.mdを参照する。掲載された推論例は1 GPU設定を使い、メッシュ抽出例はGPU 0を指定する。必要に応じてチェックポイントをckptsに配置し、設定のpretrained_model_name_or_pathを変更する。入力画像では物体を中央に配置し、高さの約80%に収めることが推奨されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、READMEのLinux System Setupに従って環境を作成する。
2. 必要なチェックポイントとSAMモデルをREADME指定の場所に配置する。ローカルチェックポイントを使う場合は設定ファイルを変更する。
3. 入力画像の前景マスクを準備する。
4. READMEのaccelerate launchによるtest_mvdiffusion_seq.pyの推論例を実行し、複数視点の法線・カラー画像を生成する。
5. instant-nsr-plディレクトリでREADMEのlaunch.pyの例に従ってメッシュを抽出する。対話操作にはpython gradio_app_recon.pyも利用できる。

## 変更履歴

- 2026-12-25: 初回登録
