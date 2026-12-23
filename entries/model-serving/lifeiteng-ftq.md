---
name: "FTQ — Flexible Trellis Quantization"
genre: "model-serving"
url: "https://github.com/lifeiteng/FTQ"
repo: "lifeiteng/FTQ"
license: "AGPL-3.0"
stars: 40
language: "C++"
created: "2026-12-02"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6701
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135602306582298940"]
fetched_at: "2026-12-23T06:49:05.607076+00:00"
---

# FTQ — Flexible Trellis Quantization

## 出来ること

- READMEによると、LLMやdiffusion transformer向けに1〜8 bpwを0.125 bpw刻みで選べる57種類のtrellis量子化を提供する。テンソル内の16行単位で異なる精度を使う機能と、CPU、Apple Metal、NVIDIA CUDA向けのネイティブカーネルを掲げている。FTQ量子化モデルの推論には、FTQ形式と融合演算を追加した作者管理のllama.cppブランチを案内している。

## 目的・背景

- READMEでは、FTQはccv向けに開発された量子化形式を起点に、独立リポジトリとして改良・最適化されたと説明されている。

## 依存関係

- READMEのllama-serverビルド手順では、FTQリポジトリの隣にlifeiteng/llama.cppのftqブランチをcloneし、CMakeでローカルのFTQソースを指定する。NVIDIA GPU向けにはCMake設定に-DGGML_CUDA=ONを追加するよう記載されている。

## 実行条件

- READMEはmacos-arm64、linux-x64、linux-x64-cuda、windows-msvc-cudaのビルドプリセットを列挙している。CUDAにはcompute capability 5.3以上が必要と記載。これらはREADME上の記載であり、ここでは実機で確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- FTQリポジトリのルートから、README記載のコマンドでFTQ対応llama.cppを取得し、llama-serverをビルドする。NVIDIA GPU向けではCMake設定に-DGGML_CUDA=ONを追加する。

```bash
git clone --branch ftq --single-branch https://github.com/lifeiteng/llama.cpp.git ../llama-ftq
cmake -S ../llama-ftq -B ../llama-ftq/build -DCMAKE_BUILD_TYPE=Release \
  -DGGML_FTQ=ON -DGGML_FTQ_DIR="$PWD"
cmake --build ../llama-ftq/build --target llama-server -j 4
```

## 変更履歴

- 2026-12-23: 初回登録
