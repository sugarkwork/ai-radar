---
name: "Relightable Neural Renderer"
genre: "3d-motion"
url: "https://github.com/LansburyCH/relightable-nr"
repo: "LansburyCH/relightable-nr"
license: "unknown"
stars: 116
language: "Python"
created: "2020-03-30"
updated: "2020-12-30"
forks: 25
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 18300
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された検証環境は Ubuntu 16.04、CUDA 9.0、gcc 4.9.2、Anaconda 3。現在の環境での実用性・再現性は未確認。ライセンスはGitHub取得情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138047416112947705"]
fetched_at: "2026-12-30T19:06:05.416083+00:00"
---

# Relightable Neural Renderer

## 出来ること

- 複数視点の画像を使って物体のニューラル表現を作り、新しい視点での描画と、新しい視点・照明での描画を行うPyTorch実装。推論例として、学習時と同じ照明での新規視点合成と、新規視点・新規照明での自由視点リライティングをREADMEが案内している。

## 目的・背景

- CVPR 2020論文「A Neural Rendering Framework for Free-Viewpoint Relighting」の実装。READMEは、未知の照明下の複数視点画像を入力し、新しい視点と照明でレンダリング可能なニューラル表現を生成すると説明している。

## 依存関係

- README記載のセットアップでは、CUDA、Conda環境、PyTorch Geometricの指定バージョン群、libopenexr-dev、および改変版neural_rendererを使用する。詳細な依存バージョンはenvironment.ymlに記載されるが、添付READMEだけでは内容を確認できない。

## 実行条件

- READMEでテスト済みとされる環境は Ubuntu 16.04、CUDA 9.0、gcc 4.9.2、Anaconda 3。独自シーンではREADME指定のデータ配置に加え、カメラ較正とproxy mesh等の準備が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの指定環境を用意し、`conda env create -f environment.yml` と `conda activate relightable-nr` を実行。2. 指定版のPyTorch Geometricと改変版neural_rendererをインストール。3. データを所定の`data/`構成に配置し、`bash preproc.sh`を実行。4. `bash train_rnr.sh`で学習。5. `test_rnr.sh`の例を使って新規視点合成または自由視点リライティングを実行。

## 変更履歴

- 2026-12-30: 初回登録
