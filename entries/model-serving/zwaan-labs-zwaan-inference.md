---
name: "Zwaan Inference"
genre: "model-serving"
url: "https://github.com/zwaan-labs/zwaan-inference"
flags: ["unverified"]
risk_notes: "投稿のTesla T4でのQwen4-35B 20.96 tok/s、llama.cpp 14.14 tok/sという数値は、README記載のQwen4-35B-A3B UD-Q4_K_XLでの20.15 tok/s、llama.cpp 14.33/15.76 tok/sと一致しません。READMEはベンチマーク条件を限定し、一般的な高速化主張ではないとしています。投稿の数値の条件と再現性は不明です。"
repo: "zwaan-labs/zwaan-inference"
stars: 8
forks: 1
open_issues: 9
size_kb: 15138
language: "C++"
created: "2026-05-23"
updated: "2026-12-31"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2138518928704073795"]
fetched_at: "2027-01-01T05:38:44.007625+00:00"
---

# Zwaan Inference

## 出来ること

- READMEによると、GGUFモデルをCPU・GPU・メモリの利用可能状況に合わせて実行する推論エンジンです。Rust製CLIとOpenAI互換デーモン、C++17ランタイム、Python SDKを提供すると記載されています。

## 目的・背景

- 限られたハードウェアで、より大きなGGUFモデルを実行することを目的に掲げています。READMEは、GPU構成やVRAM、RAM、swap、cgroup制限などを考慮したメモリ計画と、`libllama`を実行エンジンとして使わないネイティブ実行を説明しています。

## 依存関係

- READMEのLinux x86_64向けCUDA導入例では、`zwaan-inference[cuda]==0.1.2`を指定し、CUDA 12.8プラグインとNVIDIA CUDAランタイムwheelを導入します。CPU専用wheelはREADME上でlibllama、libgomp、Python依存なしと説明されています。

## 実行条件

- READMEではLinux x86_64のCPU/CUDA向けインストール例を掲載しています。物理検証済みとしてLinux x86_64 CPUとLinux NVIDIA CUDAを挙げ、Tesla T4 SM 7.5はColab CUDA 13.0での検証と記載しています。ほかのOS・バックエンドは検証区分が異なるため、READMEのPlatform & Model Supportを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86_64では、READMEの例に従いCPU専用なら`pip install "zwaan-inference==0.1.2"`、CUDAを使うなら`pip install "zwaan-inference[cuda]==0.1.2"`を実行します。続けて`zwaan plan --model /path/to/model.gguf`で計画を確認し、`zwaan chat --engine inprocess --engine-backend native --model /path/to/model.gguf ...`で実行します。

## 変更履歴

- 2027-01-01: 初回登録
