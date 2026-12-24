---
name: "AMDA"
genre: "model-serving"
url: "https://github.com/cleett/amda"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文は内蔵済みGPUカーネルを42個と記載するが、公式READMEは51個と記載している。 投稿本文は内蔵済みGPUカーネルを42個とする一方、READMEは51個（7 ISA targets）と記載しており、個数が一致しない。"
repo: "cleett/amda"
stars: 339
forks: 30
open_issues: 20
size_kb: 38996
language: "Rust"
created: "2026-11-20"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2135929749801439381"]
fetched_at: "2026-12-24T20:14:19.744988+00:00"
---

# AMDA

## 出来ること

- READMEによると、AMDAはAMD GPU上で未改変のCUDAバイナリを動かすRust製GPUランタイム兼コンパイラ。`LD_LIBRARY_PATH`を設定するか`amda-run`でコマンドを包み、CUDA、cuBLAS、cuBLASLt、NCCL、NVML等の互換ライブラリを介してLinuxカーネルに接続する。既存の`sm_61`〜`sm_90`バイナリや、READMEに列挙されたPyTorch、Triton、vLLM、llama.cpp等が対象として記載されている。

## 目的・背景

- READMEは、10〜25 GBの`/opt/rocm`ユーザー空間環境を導入せずに、AMD GPUでCUDAバイナリを実行することを目的として説明している。性能値は同じハードウェアでStock ROCm 10.2と比較したREADME上の報告であり、独立した実測としては確認していない。

## 依存関係

- READMEは実装を`std`のみのRustと説明し、外部Rust crateは不要としている。GPUとの接続にはLinuxの`/dev/kfd`等を用いる。ソースから`.cu`をビルドする場合は、READMEによると上流Clangを使用する。

## 実行条件

- READMEにはLinux向けの単体コア配布物としてx86_64のtarballとDebian/Ubuntu向け`.deb`が記載されている。実機での検証状況はGPUごとに異なり、READMEではCDNA3のMI300X/MI325Xを作者が実機確認、その他の複数GPU世代をコミュニティ確認として区別している。個別のGPU対応や性能はREADME記載の検証状況を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順概要は、配布された互換ライブラリを`LD_LIBRARY_PATH`から参照させるか、コマンドを`amda-run`で包んで実行すること。ソースから`.cu`をビルドする場合は`amda cc`または`amda-nvcc`を使い、上流Clangを指定する。具体的なインストール・実行コマンドはREADME本文を参照。

## 変更履歴

- 2026-12-24: 初回登録
