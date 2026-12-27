---
name: "Deformable 3D Gaussians"
genre: "3d-motion"
url: "https://github.com/ingra14m/Deformable-3D-Gaussians"
repo: "ingra14m/Deformable-3D-Gaussians"
license: "MIT"
stars: 1285
language: "Python"
created: "2023-09-21"
updated: "2024-06-25"
forks: 84
open_issues: 64
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 22068
archived: false
flags: ["unverified"]
risk_notes: "READMEの結果・性能値は著者の報告で、独立した実測ではありません。READMEにはGUIビューアの未実装ボタンがある旨も記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137133893006299193"]
fetched_at: "2026-12-27T16:24:26.210025+00:00"
---

# Deformable 3D Gaussians

## 出来ること

- 動的なシーンを単眼映像から再構成し、時間補間および視点合成のタスク向けにレンダリングできます。READMEではD-NeRF、NeRF-DS、HyperNeRFのデータセットを挙げています。

## 目的・背景

- 単眼動的シーン再構成の研究論文「Deformable 3D Gaussians for High-Fidelity Monocular Dynamic Scene Reconstruction」に対応する公式実装です。READMEでは、D-NeRFのLegoデータセットで学習用とテスト用シーンに不一致があるとして、評価には検証セットをテストセットとして使うことを推奨しています。

## 依存関係

- READMEの環境手順はPython 3.7、PyTorch 1.13.1+cu116、torchvision 0.14.1+cu116、およびrequirements.txtの依存パッケージを指定しています。

## 実行条件

- データセットを所定の構成で用意して学習します。D-NeRFでは`python train.py -s path/to/your/d-nerf/dataset -m output/exp-name --eval --is_blender`、NeRF-DS/HyperNeRFでは`python train.py -s path/to/your/real-world/dataset -m output/exp-name --eval --iterations 20000`を案内しています。レンダリングは`python render.py -m output/exp-name --mode render`、評価は`python metrics.py -m output/exp-name`です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEに従い、リポジトリを`--recursive`付きでcloneし、Python 3.7のconda環境を作成します。README記載のPyTorchとtorchvisionをインストールし、`pip install -r requirements.txt`を実行します。データセットに合う学習コマンドで学習した後、render.pyとmetrics.pyを実行します。

## 変更履歴

- 2026-12-27: 初回登録
