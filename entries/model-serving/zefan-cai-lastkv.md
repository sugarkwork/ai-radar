---
name: "LastKV"
genre: "model-serving"
url: "https://github.com/Zefan-Cai/LastKV"
repo: "Zefan-Cai/LastKV"
license: "MIT"
stars: 28
language: "Python"
created: "2026-10-01"
updated: "2026-11-08"
forks: 4
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 392
archived: false
flags: ["unverified"]
risk_notes: "記載された機能やコマンドの実機での動作は独立検証していない。モデル重みと基盤アセットの利用条件は、それぞれのHugging Faceリポジトリに従う。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2136902245002490197"]
fetched_at: "2026-12-26T23:49:04.068772+00:00"
---

# LastKV

## 出来ること

- 言語モデル推論、因果テキスト動画生成、新規視点合成の推論コードを提供する。言語モデルのトレーニングコードとvLLMによるサービング用コードも含む。

## 目的・背景

- 「Last Layer KV Cache is All You Need」の実装。リポジトリはLLM、動画生成、新規視点合成をそれぞれ独立したディレクトリにまとめている。

## 依存関係

- Python 3.10以上。CUDA環境に合うPyTorchを先に導入し、必要な機能に応じて `pip install -e '.[llm,videogen,nvs]'` を実行する。scaled-dot-product attentionを使い、FlashAttentionの別途導入は不要。vLLMサービングは別環境にvLLM 0.25.0を導入する。

## 実行条件

- フルWan動画生成にはCUDAが必要。LLMと新規視点合成はCPU推論にも対応するとREADMEに記載。言語モデル、動画生成、新規視点合成それぞれに例があり、追加の入力形式やメモリ条件は各機能のREADMEを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/Zefan-Cai/LastKV.git` で取得し、`cd LastKV` の後に `pip install -e '.[llm,videogen,nvs]'` を実行。LLM例: `python llm/examples/generate.py --model ZefanCai/LastKV-LLM-8B-Base --prompt "Explain why sharing a KV cache can save memory."`。動画生成や新規視点合成のコマンド例はリポジトリREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
