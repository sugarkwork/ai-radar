---
name: "Inkling 2 Mini mixB GGUF（12GB GPU向け）"
genre: "model-serving"
url: "https://huggingface.co/hridya423/Inkling-2-Mini-12GB-GGUF"
model: "hridya423/Inkling-2-Mini-12GB-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "速度・VRAM使用量・品質指標は配布者が記載した測定結果で、独立検証は未確認。対象環境はREADME記載のRTX 4070 Ti 12GB、Windows、CUDA 12.4等に限られ、他環境での再現性は未確認。上流版llama.cppではmixBを読み込めず、指定forkが必要。"
downloads: 652
likes: 1
created: "2026-11-22"
updated: "2026-11-22"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124642085621907793"]
fetched_at: "2026-12-27T07:02:33Z"
---

# Inkling 2 Mini mixB GGUF（12GB GPU向け）

## 出来ること

- Inkling 2 MiniのmixB混合2〜3bit量子化GGUFを、inkling-fast版llama.cppで実行するためのモデルと手順。作者READMEは、12GB GPUで64Kコンテキストを使う構成、チャット・ツール呼び出し・画像入力に対応するOpenAI互換サーバーの起動例を掲載しています。これらの機能説明と性能値は配布者の記載です。

## 目的・背景

- 配布者は、モデルと64Kコンテキストを12GB GPUに収めるため、mixB量子化とllama.cppのCUDA・計算グラフ最適化を組み合わせたと説明しています。モデルページには、量子化済みGGUFの読み込みに作者のinkling-fastブランチが必要で、上流llama.cppでは読み込めないとあります。

## 収録ファイル

- モデルページ記載のファイルはInkling-2-Mini-mixB.gguf（10.3 GiB）とmmproj-Inkling-2-Mini-BF16.gguf（0.6 GiB、vision projector）。

## 実行条件

- READMEの要件はNVIDIA GPU 12GB VRAM、空きディスク約12GB。WindowsのRTX 40シリーズ（sm_89）向けにはリリースの2つのzipを同じフォルダへ展開する手順、Linuxまたは他のNVIDIA GPU向けにはinkling-fastブランチをCUDA有効でビルドする手順があります。記載されたベンチマーク環境はRTX 4070 Ti 12GB、i9-13900K、Windows、CUDA 12.4です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの手順では、まずinkling-fast版llama.cppを用意し、`hf download hridya423/Inkling-2-Mini-12GB-GGUF --local-dir Inkling-2-Mini-12GB`でモデルとvision projectorを取得します。続いてREADME掲載の`llama-server`コマンドを使い、`-c 65536`、`-ub 512`、KV cacheの`q8_0`指定、最後の2層のexpertをCPUへ割り当てる`-ot`指定などを設定します。READMEはVRAM設定変更後に`nvidia-smi`で使用量を確認するよう記載しています。

## 変更履歴

- 2026-12-27: 初回登録
