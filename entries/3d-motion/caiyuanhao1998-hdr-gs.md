---
name: "HDR-GS"
genre: "3d-motion"
url: "https://github.com/caiyuanhao1998/HDR-GS"
repo: "caiyuanhao1998/HDR-GS"
license: "MIT"
stars: 384
language: "Python"
created: "2024-05-24"
updated: "2026-12-19"
forks: 16
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 50
size_kb: 209581
archived: false
flags: ["unverified"]
risk_notes: "1000倍高速などの性能は論文・作者側の主張であり、ここでは独立実測していない。READMEに示された構成の動作も独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123098924798071071"]
fetched_at: "2026-12-24T06:13:57.554894+00:00"
---

# HDR-GS

## 出来ること

- HDRの新規視点合成を行うGaussian Splattingの公式実装。READMEでは学習、評価、スパイラル動画のレンダリングに対応すると説明し、LDR/HDRの新規視点合成を行うオンラインデモも案内している。データをStructure-from-Motionで再キャリブレーションしたと記載。

## 目的・背景

- NeurIPS 2024論文「HDR-GS: Efficient High Dynamic Range Novel View Synthesis at 1000x Speed via Gaussian Splatting」の公式実装。1000倍高速という表現は論文タイトルにある作者側の主張で、独立実測値としては確認していない。

## 依存関係

- READMEの環境構築手順ではConda環境 `hdr_gs` と `environment.yml` を使用し、Python 3.10、PyTorch、Hugging Face CLI、デモ依存関係を導入する。2つのCUDA拡張のビルドにはCUDA開発ツールキット（`nvcc`）と互換性のあるC++コンパイラが必要。Condaの `cudatoolkit` はランタイムライブラリであり `nvcc` を含まないと説明。

## 実行条件

- READMEではCUDA 11.8とGCC 11のLinux構成をテスト済みとしている。WindowsではCUDA対応のVisual Studioビルド環境を使い、拡張インストール前にコマンドプロンプトで `set DISTUTILS_USE_SDK=1` を実行するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/caiyuanhao1998/HDR-GS --recursive` で取得し、リポジトリ内で `conda env create --file environment.yml`、`conda activate hdr_gs` を実行。2. CUDA開発ツールキットと互換C++コンパイラを用意し、環境内で `python -m pip install --no-build-isolation ./submodules/diff-gaussian-rasterization ./submodules/simple-knn` を実行。3. 再キャリブレーション済みデータをGoogle Drive、Baidu Disk、またはHugging Faceデータセットから取得し、`data_hdr/` に配置。Hugging Face経由の場合、Git LFSを用いて `git lfs install` と `git clone https://huggingface.co/datasets/CaiYuanhao/HDR-GS data_hdr` を実行する。

## 変更履歴

- 2026-12-24: 初回登録
