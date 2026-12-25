---
name: "FlashInfer"
genre: "model-serving"
url: "https://github.com/flashinfer-ai/flashinfer"
repo: "flashinfer-ai/flashinfer"
stars: 7180
forks: 2032
open_issues: 2025
size_kb: 409167
language: "Cuda"
created: "2023-07-22"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2123718930019807354"]
fetched_at: "2026-12-25T19:45:54.698786+00:00"
---

# FlashInfer

## 出来ること

- Attention、GEMM、MoE向けの統一APIと複数バックエンドを提供します。READMEはprefill・decode・混合バッチ向けの最適化、KV cache対応、量子化演算、samplingなどを機能として説明しています。対応GPUでも機能ごとに対応状況が異なるとREADMEに注記があります。

## 目的・背景

- 多様なGPUアーキテクチャ上でLLM推論に使うGPUカーネルとカーネル生成機能を提供するライブラリです。性能に関する記述はREADMEの説明であり、ここでは独立した実測結果として扱っていません。

## 依存関係

- READMEの基本例はPythonからPyTorchとFlashInferを読み込み、CUDAデバイス上で実行します。パッケージ導入時に依存関係がインストールされます。

## 実行条件

- READMEはSM75（Turing）以降のGPUを挙げ、GPU世代ごとの例を掲載しています。Blackwell（SM100+）向けCuTe DSLカーネルにはCUDA 13 extraが必要と記載されています。機能ごとのGPU対応には差があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install flashinfer-python` で導入します。初回利用を速め、オフライン利用向けにカーネルを用意する場合は `flashinfer download-kernels` を実行します。設定確認は `flashinfer show-config`。READMEの基本例では `import torch`、`import flashinfer` の後、CUDA上のテンソルを作成して `flashinfer.single_decode_with_kv_cache(q, k, v)` を呼び出します。

## 変更履歴

- 2026-12-25: 初回登録
