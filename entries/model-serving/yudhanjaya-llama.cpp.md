---
name: "SenseNova Loop向け fused mHC Sinkhorn llama.cpp fork"
genre: "model-serving"
url: "https://github.com/yudhanjaya/llama.cpp"
repo: "yudhanjaya/llama.cpp"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-11-19"
updated: "2026-11-19"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 426463
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・精度・長文脈結果は配布者の報告であり、独立実測では未確認。CUDA 13.0、RTX 3080 10 GBなど記載条件に依存する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124685876424843269"]
fetched_at: "2026-12-27T07:50:47.406734+00:00"
---

# SenseNova Loop向け fused mHC Sinkhorn llama.cpp fork

## 出来ること

- SenseNova-Loop-9BのmHC Sinkhorn処理を`GGML_OP_MHC_SINKHORN2` fused opで実行し、READMEによればCUDAでは20回の反復をレジスタ内で処理する。FP32 router matmulをCUDA側で処理する変更も含む。README記載の比較ではRTX 3080 10 GB環境でQ5_K_Mのdecodeがupstreamの12.1 tokens/sから44.5 tokens/s。これらの性能値はREADMEでの配布者報告。

## 目的・背景

- READMEは、元の実装が小さなkernel launchを多数発生させ、decode stepあたり約53,000 graph nodesとなること、およびFP32 router matmulがCUDA backendでCPUへ回っていたことを変更理由として説明している。

## 依存関係

- CUDAビルドにはCUDA toolkitが必要。READMEはnvccとリンク対象libcudartを同じCUDA toolkitに揃えるよう記載し、例としてCUDA 13のnvccとUbuntuのCUDA 12パッケージの組み合わせでMoEモデルに`invalid argument`が起きるとしている。

## 実行条件

- README記載のビルドコマンドは`cmake -B build -DGGML_CUDA=ON && cmake --build build -j`。`-DCUDAToolkit_ROOT=`でnvccと同じtoolkitを指定する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応するCUDA toolkitを用意し、nvccとリンク対象libcudartを同じtoolkitに揃える。
2. リポジトリで`cmake -B build -DGGML_CUDA=ON && cmake --build build -j`を実行する。
3. 既定ではfused opとGPU routerが有効。A/B確認用に`SENSENOVA_MHC_UNFUSED=1`、routerのFP32 precision要求を外すには`SENSENOVA_MHC_GPU_ROUTER=1`、従来のCUDA判定へ戻すには`GGML_CUDA_F32_PREC_MMVF=0`を設定できる。

## 変更履歴

- 2026-12-27: 初回登録
