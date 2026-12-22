---
name: "rooflab"
genre: "model-serving"
url: "https://github.com/scientist42-lab/rooflab"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿の投機的デコード値133→354 tok/sはREADMEのGemma-4-26B-A4B Lossless MTP K=6値150.9→384.2 tok/sと異なる。ベンチマーク条件または差の理由はREADMEで確認できない。 投稿の投機的デコード時の数値（133→354 tok/s）はREADMEのMTP K=6の数値（150.9→384.2 tok/s）と一致せず、条件や差の理由はREADMEから確認できない。投稿とREADMEの実用性能は独立検証されていない。"
repo: "scientist42-lab/rooflab"
stars: 6
forks: 0
open_issues: 0
size_kb: 45698
language: "Python"
created: "2026-11-26"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 36
commits_90d: 36
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135181626116297146"]
fetched_at: "2026-12-22T06:00:04.202841+00:00"
---

# rooflab

## 出来ること

- READMEはrooflabをGPU/CPU向けの測定・ベンチマークツールキットと説明し、オプションのllama.cpp CUDAカーネル一式を掲載している。READMEのRTX 3090表ではGemma-4-26B-A4Bの通常モードがstock 158.6、rooflab 279.3 tok/s、Lossless MTP K=6がstock 150.9、rooflab 384.2 tok/sと記載されている。これらはREADMEに記されたベンチマーク値であり、独立実測値ではない。

## 目的・背景

- READMEは、仕様表から推測するのではなくGPU/CPUワークロードの実測によりボトルネックを把握するツールとして説明している。投稿者は同じRTX 3090とGemma 4 26B、同じ量子化で速度が向上したと述べている。

## 依存関係

- Python CLIはPython 3.10以上で、READMEによれば`pip install -e .`でサードパーティーパッケージを導入しない。CUDAカーネルスタックはDocker、Linuxバイナリ、またはソースビルドの選択肢が記載されている。

## 実行条件

- READMEのCUDAカーネル節はDockerまたはLinuxバイナリを案内し、対応範囲をsm_80〜sm_120としている。Docker実行例ではNVIDIA GPUを公開し、モデルGGUFを`/models`へ読み取り専用でマウントする。ソースビルド例はggml-org/llama.cppの特定コミットをcheckoutしてパッチ適用とCUDAビルドを行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例に従い、モデルGGUFを`/models`に置いて`docker run --rm --gpus all -p 8080:8080 --ulimit memlock=-1 -v "$PWD/models:/models:ro" -v rooflab-cache:/cache ghcr.io/scientist42-lab/rooflab-llamacpp:cuda /models/<モデルGGUF>`を実行する。READMEはLinuxバイナリとソースビルドの手順も掲載している。

## 変更履歴

- 2026-12-22: 初回登録
