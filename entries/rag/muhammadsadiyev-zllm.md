---
name: "zLLM"
genre: "rag"
url: "https://github.com/MuhammadSadiyev/zllm"
repo: "MuhammadSadiyev/zllm"
flags: ["unverified"]
risk_notes: "投稿にあるKVキャッシュ圧縮、FFNカーネル、出力層の個別ベンチマーク値と精度の記述は、添付READMEでは確認できないため掲載していない。README記載の速度・品質に関する数値も作者側の説明で、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
stars: 44
forks: 6
open_issues: 0
size_kb: 1244
language: "C"
created: "2026-12-26"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 56
commits_90d: 56
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/OLDPANN/status/2137868006869143578"]
fetched_at: "2026-12-31T21:17:40.831795+00:00"
---

# zLLM

## 出来ること

- Qwen2.5系モデルをローカルで実行するC製推論ランタイム。任意機能として文書を一度インデックス化してSSDに保存し、質問応答やOpenAI APIサーバーとしての提供を行うPythonラッパーも記載されている。

## 目的・背景

- READMEでは、文書のメモリをSSDへ保存し、質問のたびに文書を読み直す処理を避ける用途を説明している。

## 依存関係

- 基本のCランタイムはPython、PyTorch、CUDA ToolkitなしでビルドできるとREADMEに記載。GPU実行ではNVIDIAドライバーとlibnvrtcが必要。文書メモリのPython機能はPyTorchを使い、llama-serverを利用する経路も記載されている。

## 実行条件

- README記載の対象はLinux / Windows x86_64のCPUとNVIDIA GPU。CPUはAVX2またはAVX-512、GPUデコードはsm_70以上、Tensor Coreを使うchunk-8 prefillとdraft機能はsm_80以上。Apple Silicon MetalとAMDバックエンドは対象外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの文書メモリ例は `pip install -e ".[rag]"` で追加機能を導入し、`zllm index ./docs --out ./idx` でtxt / md / pdfを索引化、`zllm ask ./idx "質問文"` で質問する。`zllm serve ./idx --port 8000` でサーバーを起動する例もある。

## 変更履歴

- 2026-12-31: 初回登録
