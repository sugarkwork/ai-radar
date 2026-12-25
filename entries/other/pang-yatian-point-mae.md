---
name: "Point-MAE"
genre: "other"
url: "https://github.com/Pang-Yatian/Point-MAE"
flags: ["unverified"]
risk_notes: "掲載精度は作者の報告値。独立した再現性・実行性能の検証は未実施。READMEにWindows対応の明記はない。"
repo: "Pang-Yatian/Point-MAE"
stars: 653
forks: 76
open_issues: 3
size_kb: 1353
language: "Python"
created: "2022-03-09"
updated: "2025-03-31"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136122225300492361"]
fetched_at: "2026-12-25T01:18:49.648435+00:00"
---

# Point-MAE

## 出来ること

- 点群の一部をマスクし、可視部分から欠けた点群を復元する自己教師あり学習を扱う。事前学習、ScanObjectNN・ModelNet40での分類、ShapeNetPartでのパーツ分割用の設定と学習済み重みへのリンクがある。READMEではScanObjectNNのhardest設定で85.18%、ModelNet40の8k設定で94.04%の分類精度を報告している。

## 目的・背景

- 点群から形状特徴を学習し、分類やパーツ分割に利用する研究実装。作者はPoint-BERTなどを基に実装したと記載している。

## 依存関係

- README記載の要件はPyTorch 1.7.0以上1.11.0未満、Python 3.7以上、CUDA 9.0以上、GCC 4.9以上、torchvision。requirements.txtに加え、Chamfer Distance、EMD、PointNet++、GPU kNNの導入手順がある。

## 実行条件

- READMEの学習例はCUDA_VISIBLE_DEVICESでGPUを指定する。Linuxカーネル6.0以上向けにはChamfer Distanceのビルド時にヘッダーとコンパイラを設定する回避策が掲載されている。データセットの準備はDATASET.mdを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い依存関係を導入し、ShapeNetを準備する。リポジトリ直下で `CUDA_VISIBLE_DEVICES=<GPU> python main.py --config cfgs/pretrain.yaml --exp_name <output_file_name>` を実行する。分類への微調整は `CUDA_VISIBLE_DEVICES=<GPUs> python main.py --config cfgs/finetune_scan_hardest.yaml --finetune_model --exp_name <output_file_name> --ckpts <path/to/pre-trained/model>` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
