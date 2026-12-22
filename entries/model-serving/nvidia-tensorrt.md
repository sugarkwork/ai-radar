---
name: "NVIDIA TensorRT"
genre: "model-serving"
url: "https://github.com/NVIDIA/TensorRT"
repo: "NVIDIA/TensorRT"
stars: 13535
forks: 2441
open_issues: 749
size_kb: 154170
language: "C++"
created: "2019-05-02"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 16
commits_90d: 21
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135073565380694142"]
fetched_at: "2026-12-22T00:29:57.193382+00:00"
---

# NVIDIA TensorRT

## 出来ること

- 公式READMEによると、このリポジトリはTensorRTのOSSコンポーネントを収録し、TensorRTプラットフォームの利用例を示すサンプルアプリケーションを含む。TensorRT Pythonパッケージは `pip install tensorrt` で導入できると案内されている。

## 目的・背景

- TensorRTはAI推論ワークフローの高速化を目的とする。READMEは、リポジトリのOSS部分がTensorRT GAリリースの一部に拡張や修正を加えたものと説明している。

## 依存関係

- README記載のOSSビルド前提はTensorRT GA 11.5.0.63、CUDA 13.5.1または12.9.0、GNU make 4.1以上、CMake 3.31以上、Python 3.10〜3.14.x、pip 19.0以上など。cuDNN 8.9は任意。マルチデバイス対応を有効にして特定サンプルをビルドする場合はNCCL 2.19以上3.0未満が必要。

## 実行条件

- READMEにはLinux x86_64向けのUbuntu 24.04、Rocky Linux 8のコンテナビルド例と、Jetson向けaarch64クロスコンパイル例がある。TensorRT GA配布物はLinuxおよびWindows x86_64向けにCUDA 13.5または12.9の例が掲載されている。記載された版や条件はREADMEの案内に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonパッケージを使う場合は `pip install tensorrt`。OSSをビルドする場合、READMEはまず `git clone -b main https://github.com/nvidia/TensorRT TensorRT`、`cd TensorRT`、`git submodule update --init --recursive` を案内している。その後、TensorRT GAビルドを用意し、必要な前提ソフトを揃えてビルド環境を設定する。

## 変更履歴

- 2026-12-22: 初回登録
