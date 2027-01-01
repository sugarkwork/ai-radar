---
name: "VIGS-SLAM"
genre: "3d-motion"
url: "https://github.com/cvg/VIGS-SLAM"
repo: "cvg/VIGS-SLAM"
stars: 246
forks: 23
open_issues: 1
size_kb: 25853
language: "Python"
created: "2026-07-02"
updated: "2026-07-07"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2138802389486563784"]
fetched_at: "2027-01-01T06:40:41.324536+00:00"
---

# VIGS-SLAM

## 出来ること

- RGBフレームとIMU読み取りを入力として、カメラ軌跡を追跡しながら3D Gaussianマップを再構成する。READMEでは高精細なマップをうたっているが、ここでは著者側の説明として扱う。

## 目的・背景

- Visual Inertial Gaussian Splatting SLAMとして、視覚情報と慣性情報を使ったカメラ追跡と3Dマッピングを目的とする。

## 依存関係

- README記載のRTX 5090向けConda環境はPyTorch 2.8（CUDA 12.8ビルド）。CUDAカーネル拡張のビルドにCUDA 12.8が必要。IMU C++モジュールは任意で、未ビルド時はPython実装へ自動的にフォールバックするとREADMEにある。

## 実行条件

- READMEはRTX 5090向け環境を提示し、他のGPUでも動作するはずと記載。CUDA 12.8を前提とするビルド手順がある。実行時の独立検証結果は提示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをサブモジュール込みで取得し、`environment_5090.yaml`からConda環境を作成・有効化する。README記載の依存パッケージを導入し、`python setup.py install`でCUDA拡張をビルドする。Omnidataの深度・法線モデル重みを`pretrained_models`へ取得する。デモ実行の詳細はREADMEのRun Demo節を参照。

## 変更履歴

- 2027-01-01: 初回登録
