---
name: "NICE-SLAM"
genre: "3d-motion"
url: "https://github.com/cvg/nice-slam"
repo: "cvg/nice-slam"
license: "Apache-2.0"
stars: 1598
language: "Python"
created: "2022-03-28"
updated: "2023-03-10"
forks: 209
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 159658
archived: false
flags: ["unverified"]
risk_notes: "READMEのデモ注記では、デモの設定・性能は論文と異なる場合があるとされている。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137503844804317655"]
fetched_at: "2026-12-29T04:05:54.254242+00:00"
---

# NICE-SLAM

## 出来ること

- RGB-Dフレームを使ってカメラ軌跡を推定し、室内シーンの密な3D形状を再構成する。公式READMEにはScanNet、Replica、TUM RGB-Dなどの実行例と、再構成結果を表示するインタラクティブビジュアライザーの手順がある。

## 目的・背景

- CVPR 2022で発表されたNICE-SLAMの公式実装。READMEは、大規模な室内シーンにおける密な形状再構成とカメラ追跡を目的として説明している。

## 依存関係

- READMEはAnaconda環境の作成を案内し、Linuxでは環境作成前にlibopenexr-devをインストールするよう記載している。

## 実行条件

- README記載のデモは500フレームのScanNetシーケンスを使い、実行には数分・約5GBのGPUメモリが必要とされる。デモ設定や性能は論文と異なる場合がある。ほかの実行例では対応データセットのデータを別途用意する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでは先に`sudo apt-get install libopenexr-dev`を実行し、`conda env create -f environment.yaml`、`conda activate nice-slam`で環境を作成する。続いて`bash scripts/download_demo.sh`でデモデータを取得し、`python -W ignore run.py configs/Demo/demo.yaml`を実行する。結果は`python visualizer.py configs/Demo/demo.yaml`で表示できる。

## 変更履歴

- 2026-12-29: 初回登録
