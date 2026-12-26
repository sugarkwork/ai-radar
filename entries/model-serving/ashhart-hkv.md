---
name: "HorizonKV (HKV)"
genre: "model-serving"
url: "https://github.com/ashhart/HKV"
repo: "ashhart/HKV"
license: "MIT"
stars: 135
language: "Python"
created: "2026-12-26"
updated: "2026-12-26"
forks: 12
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 861
archived: false
flags: ["unverified"]
risk_notes: "READMEのメモリ削減・速度・精度などの数値は作者が掲載したレシートに基づく主張で、ここでは独立に検証していない。利用環境での再現性も未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136807993857413135"]
fetched_at: "2026-12-26T15:25:56.934909+00:00"
---

# HorizonKV (HKV)

## 出来ること

- READMEでは、凍結済みTransformer、Sparse MoE、Hybrid QSA、MLA向けに、KVキャッシュの一部をNVMeに保存する仕組みを説明。Apple Silicon MLX向けアダプター、PyTorch/CUDA MLA向けコード、TensorFold向けCLIが挙げられている。Python APIではモデルへのアタッチ、キャッシュ統計の取得、セッション保存・再開の例を掲載。

## 目的・背景

- 会話の長さに応じて増えるKVキャッシュのGPUメモリ使用を抑えることを目的としている。READMEはGPU作業領域を一定量に保ち、冷たいブロックをNVMeへ退避すると説明している。

## 依存関係

- README記載ではApple Silicon向けにPyTorchは必須ではなく、CUDA MLAバックエンドではPyTorchが任意依存。例ではmlx_lmを使用する。追加の依存関係の全容はREADME抜粋から確認できない。

## 実行条件

- READMEに記載されたバックエンドはApple Silicon MLX、PyTorch/CUDA MLA、Native Zig/Metal。CUDA MLAはDeepSeek-V2/V3/V4向けサーバー用と説明され、TensorFold連携はNative Zig/Metal CLIとして記載されている。各バックエンドの詳細なOS・バージョン要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `pip install git+https://github.com/ashhart/HKV.git`。MLXのPython例ではモデルをロードし、`horizonkv.attach(model, nvme_dir="/tmp/hkv_l4")` を呼び出してからキャッシュを作成する。

## 変更履歴

- 2026-12-26: 初回登録
