---
name: "CDNA4_llama.cpp"
genre: "model-serving"
url: "https://github.com/jebchowDCGPU/CDNA4_llama.cpp"
repo: "jebchowDCGPU/CDNA4_llama.cpp"
flags: ["unverified"]
risk_notes: "ベンチマークや品質ゲートの数値はREADMEに記載された作者側の報告で、独立した実測としては確認していない。記載のビルド要件はROCm 7.2以上、hipcc、hipblaslt、rocblas、CMake。対応ハードウェアとしてREADMEが明記するのはAMD Instinct MI350P（gfx950）。"
stars: 0
forks: 0
open_issues: 0
size_kb: 484486
language: "C++"
created: "2026-12-26"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137535963496669238"]
fetched_at: "2026-12-28T14:44:24.377145+00:00"
---

# CDNA4_llama.cpp

## 出来ること

- READMEによると、CDNA4（gfx950）向けのカスタムカーネルとllama-serverの変更を含むllama.cpp fork。MI350Pでの大規模MoEモデル利用を対象に、ビルド、サーバー起動、設定変更の例を掲載している。Prometheus metricsやHIP graph cacheなどの機能もREADMEに記載されている。

## 目的・背景

- READMEは、AMD Instinct MI350P（144 GiB HBM3E）上でNemoChonk-Flash-422B-A24Bなどを扱うためのCDNA4最適化forkと説明している。記載のベンチマーク、品質検査、性能向上はREADME内の作者側の報告。

## 依存関係

- README記載のビルド要件はROCm 7.2以上、hipcc、hipblaslt、rocblas、CMake。

## 実行条件

- READMEのビルド手順はMI350P／gfx950を対象とし、GGML_HIP、AMDGPU_TARGETS=gfx950、HIP graphs、ROCWMMA FATTNを指定してReleaseビルドする。起動例はNemoChonk-Flash-422B-A24BのGGUFモデルを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`cmake -B build-opt -S . -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx950 -DGGML_HIP_GRAPHS=ON -DGGML_HIP_ROCWMMA_FATTN=ON -DCMAKE_BUILD_TYPE=Release`で構成し、`cmake --build build-opt --target llama-server llama-bench llama-perplexity test-backend-ops -j "$(nproc)"`でビルドする。起動は`MODEL=/path/to/model.gguf ./scripts/mi350p/start_prod.sh`。READMEの既定設定はNP=4、CTX=1048576、UBATCH=1024など。

## 変更履歴

- 2026-12-28: 初回登録
