---
name: "SC-GS"
genre: "3d-motion"
url: "https://github.com/CVMI-Lab/SC-GS"
repo: "CVMI-Lab/SC-GS"
license: "MIT"
stars: 662
language: "Python"
created: "2023-12-04"
updated: "2025-06-27"
forks: 42
open_issues: 32
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 101209
archived: false
flags: ["unverified"]
risk_notes: "手順と機能の記述は公式READMEに基づきますが、実用性・再現性は独立に確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134219692285780345"]
fetched_at: "2026-12-22T09:41:54.644660+00:00"
---

# SC-GS

## 出来ること

- 単眼の動的動画から得た画像列を入力として、疎な制御点で動きを表現し、3D Gaussianを駆動して動的視点合成とモーション編集を行う手法とコードを公開しています。READMEにはGUIでの学習、評価、制御点の表示、ARAPによる編集の手順があります。

## 目的・背景

- シーンの見た目を表す多数の3D Gaussianと、動きを制御する少数の制御点を分けて表現し、制御点を使った動的シーンの編集を可能にすることを目的としています。

## 依存関係

- READMEの導入手順では、リポジトリを`--recursive`付きでcloneし、`requirements.txt`と同梱の`diff-gaussian-rasterization`、`simple-knn`をインストールします。個別の依存バージョンや必要なGPU・CUDA環境は、確認できたREADME記載範囲では特定できません。

## 実行条件

- READMEの例はPythonで`train_gui.py`や`render.py`を実行し、`CUDA_VISIBLE_DEVICES=0`を指定します。学習例にはデータセットの`source_path`が必要です。必要なGPU/CUDAのバージョンやデータセットの準備条件は、確認できた記載からは特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿って、`git clone https://github.com/yihua7/SC-GS --recursive`で取得し、`cd SC-GS`、`pip install -r requirements.txt`、`pip install ./submodules/diff-gaussian-rasterization`、`pip install ./submodules/simple-knn`を実行します。GUI学習例は`CUDA_VISIBLE_DEVICES=0 python train_gui.py --source_path YOUR/PATH/TO/DATASET/jumpingjacks --model_path outputs/jumpingjacks --deform_type node --node_num 512 --hyper_dim 8 --is_blender --eval --gt_alpha_mask_as_scene_mask --local_frame --resolution 2 --W 800 --H 800 --gui`です。READMEによれば、学習開始後にUIの`Node`ボタンで制御点を表示できます。

## 変更履歴

- 2026-12-22: 初回登録
